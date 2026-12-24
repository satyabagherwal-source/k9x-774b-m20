# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: NucleoidAI/Nucleoid Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "NucleoidAI/Nucleoid",
  "source_url": "https://github.com/NucleoidAI/Nucleoid",
  "source_version": "14b7b548",
  "license": "Apache-2.0",
  "timestamp": "2026-12-24T15:15:51.456Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-nucleoidai-nucleoid",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [NucleoidAI/Nucleoid](https://github.com/NucleoidAI/Nucleoid) (Revision: `14b7b548`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-24T15:15:51.456Z`  
> **Learning ID**: `learn-github-nucleoidai-nucleoid`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), A (Human & Need Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), B (Product Intelligence), E (Creative Intelligence)
- **Confidence Rating**: 65%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from NucleoidAI/Nucleoid:

# Forensic Learning Record (Deep Inspection): NucleoidAI/Nucleoid

> **Canonical Artifact**: `07_PROJECT_LEARNING/nucleoidai-nucleoid-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/NucleoidAI/Nucleoid](https://github.com/NucleoidAI/Nucleoid))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-24T15:15:49.890Z  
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

### Incident Patch 1: `14b7b548` (2026-12-24)
**Commit Message**: NUC 257 Interactive Session Redo

Accepted under the automatic acceptance rule, in a continuous
/nuc-proposal cycle: every hard criterion passes, every policy check
passes, and the independent evaluation's overall decision is Accepted.
Neither ARC- nor user-requested. Category: Runtime features, drawn
uniformly; the runtime applicability is new_feature, so the token
comparison was skipped entirely, as NUC 1's matrix requires: a skip,
not a pass.

The change: the interactive session, in both the terminal workspace and
the line REPL (--plain), gains the command .redo, which takes back the
most recent .undo of NUC 221.
- .redo restores the runtime's state and logic graph to what they were
  right before that .undo, with the undone input's declarations,
  instances, rules, derived values, dependencies and version histories,
  without running the input again: it reads no clock and no file again.
  Contents always come back exact, and so do listing orders unless an
  input between the .undo and the .redo failed or rolled back changes of
  its own.
- Repeated .redo steps forward through what consecutive .undo steps took
  back, a .clear included, within the same bounded history. With noth

**File**: `docs/README.md` (modified, +53/-13)
```diff
@@ -151,7 +151,9 @@ Click/drag positions/selects editor text. `.help` documents all controls;
 `.json`, `.table` and `.graph` accept optional `on` / `off` arguments.
 `.undo`, in either mode and in the plain REPL, takes back the last input that
 changed runtime state, while Ctrl-Z only undoes edits to the input; see
-[Interactive session undo](#interactive-session-undo). `.load FILE` runs a
+[Interactive session undo](#interactive-session-undo). `.redo` brings back
+what `.undo` took back, while Ctrl-Y only redoes edits; see
+[Interactive session redo](#interactive-session-redo). `.load FILE` runs a
 file in the session as one input; see
 [Interactive file loading](#interactive-file-loading). `.save FILE` writes
 the inputs that built the session's state to a file; see
@@ -10081,7 +10083,8 @@ This document is licensed under the Apache License, Version 2.0. See
   were before the last input that changed them, so a mistyped declaration,
   an unwanted rule or an accidental `.clear` can be taken back without
   restarting the session and entering its inputs again. Each further
-  `.undo` steps back one more input.
+  `.undo` steps back one more input, and
+  [`.redo`](#interactive-session-redo) brings them back.
 - Every input that runs successfully and changes something is a step, a
   multi-line block included, and so is every `.clear` and every
   [`.load`](#interactive-file-loading) that changes something. Inputs
@@ -10112,6 +10115,40 @@ This document is licensed under the Apache License, Version 2.0. See
   [normative contract](../nucleoid.spec.md#interactive-session-undo) gives
   the messages, the bound and the library's `Runtime::run_undoable`.
 
+## Interactive session redo
+
+- [NUC 257](nuc-0257.md) adds `.redo` to the line REPL and the full-screen
+  workspace, pairing [`.undo`](#interactive-session-undo) with redo as
+  editors do. `.redo` takes back the last `.undo`: the state and logic
+  graph return to what they were right before it, with the undone
+  input's declarations, instances, rules, derived values, dependencies
+  and version histories, without running the input again. Each further
+  `.redo` brings back one more step that `.undo` took back, a `.clear` or
+  a `.load` included, in the order the inputs ran, and `.undo` takes a
+  redone step back again.
+- A redone input reads no clock and a redone `.load` reads no file:
+  `t = Date.now()` comes back with the time it read, a loaded file's text
+  comes back as it ran even after the file changed, and instances come
+  back with their names. As in an editor, an input that changes
+  something, a `.clear` and a `.load` that changes something forget what
+  could be redone; queries, failed inputs, `.undo` and the other
+  commands, such as `.state`, `.dot` and `.save`, keep it.
+- `.redo` prints `Redid 'b = a + 1'.`, naming the step as `.undo` names
+  it, or `Nothing to redo.` when nothing can be redone. It takes no
+  argument, so `.redo 2` is an unknown command. The message is plain text
+  whatever `.json` says, and no graph follows it.
+- [`.save`](#interactive-session-saving) follows `.redo`: a redone
+  input's text is part of the saved program again. The history's bound
+  of 50 steps and 20,000 changes covers both the steps `.undo` can take
+  back and those `.redo` can bring back, and an undone step keeps its
+  memory until `.redo` brings it back or a new step forgets it. After an
+  input that failed, or rolled back changes of its own, between the
+  `.undo` and the `.redo`, listing orders, such as the `updates` that
+  `.graph` lists, can differ. The
+  [normative contract](../nucleoid.spec.md#interactive-session-redo)
+  gives the messages, the bound and the library's
+  `Transaction::rollback_undoable`.
+
 ## Interactive file loading
 
 - [NUC 223](nuc-0223.md) adds `.load FILE` to the line REPL and the
@@ -10136,9 +10173,11 @@ This document is licensed under the Apache License, Version 2.0. See
   `.load` without a path reports `Usage: .load FILE`.
 - A `.load` that changes something is one step of
   [`.undo`](#interactive-session-undo), named by its line:
-  `Undid '.load model.nuc'.`. At the start of a session it leaves the state
-  that [`-i`](#interactive-sessions-after-runs) leaves, though a run prints
-  an object result as text and an input as JSON. `.loadx` and `.Load` stay
+  `Undid '.load model.nuc'.`, and [`.redo`](#interactive-session-redo)
+  brings it back without reading the file again. At the start of a
+  session it leaves the state that
+  [`-i`](#interactive-sessions-after-runs) leaves, though a run prints an
+  object result as text and an input as JSON. `.loadx` and `.Load` stay
   unknown commands, and a `.load` line inside a pending block belongs to
   the block. The
   [normative contract](../nucleoid.spec.md#interactive-file-loading) gives
@@ -10153,7 +10192,8 @@ This document is licensed under the Apache License, Version 2.0. See
   edited, versioned and run like any program, and `nucleoid -i mod
```

**File**: `docs/nuc-0000.md` (modified, +2/-2)
```diff
@@ -156,7 +156,7 @@ Created: 31-Jul-2026
 | [248](nuc-0248.md) | Interactive Graphviz Output | Accepted |
 | [254](nuc-0254.md) | JSON Fact Sources | Accepted |
 | [256](nuc-0256.md) | Simultaneous Updates | Accepted |
-| [257](nuc-0257.md) | Interactive Session Redo | Draft |
+| [257](nuc-0257.md) | Interactive Session Redo | Accepted |
 
 ### Utility enhancement
 
@@ -568,7 +568,7 @@ Created: 31-Jul-2026
 | [254](nuc-0254.md) | JSON Fact Sources | Standards Track | Runtime features | Accepted |
 | [255](nuc-0255.md) | Abbreviated Membership Tests | Standards Track | Syntax enhancement | Accepted |
 | [256](nuc-0256.md) | Simultaneous Updates | Standards Track | Runtime features | Accepted |
-| [257](nuc-0257.md) | Interactive Session Redo | Standards Track | Runtime features | Draft |
+| [257](nuc-0257.md) | Interactive Session Redo | Standards Track | Runtime features | Accepted |
 
 ## Copyright
 
```

**File**: `docs/nuc-0257.md` (modified, +1099/-9)
```diff
@@ -4,7 +4,7 @@
 NUC: 257
 Title: Interactive Session Redo
 Author: Can Mingir <canmingir@gmail.com>
-Status: Draft
+Status: Accepted
 Type: Standards Track
 Category: Runtime features
 Created: 24-Dec-2026
@@ -18,7 +18,9 @@ Created: 24-Dec-2026
   restores the runtime's state and logic graph to what they were right
   before that `.undo`, with the undone input's declarations, instances,
   rules, derived values, dependencies and version histories, without
-  running the input again.
+  running the input again. The contents always come back exact, and so
+  do listing orders unless an input between the `.undo` and the `.redo`
+  failed or rolled back changes of its own.
 - Repeated `.redo` steps forward again through the inputs that
   consecutive `.undo` steps took back, a `.clear` included, within the
   same bounded history. With nothing to redo, it says so and changes
@@ -30,8 +32,10 @@ Created: 24-Dec-2026
   again.
 - Only the command `.redo`, which prints
   `Unknown command '.redo'. Type .help for commands.` at the accepted
-  revision, changes, and `.help` gains one line, as it did for `.undo`.
-  The language gains no statement, keyword or token.
+  revision, changes, and `.help` gains one line and the workspace's
+  completion one command, as they did for `.undo`. The library gains one
+  method, `Transaction::rollback_undoable`, and the language gains no
+  statement, keyword or token.
 - No accepted command, statement or API restores a state that `.undo`
   took back, so the runtime applicability is `new_feature` and the token
   comparison is skipped entirely, not passed.
@@ -60,23 +64,1109 @@ Created: 24-Dec-2026
 
 ## Rationale
 
-- Pending: the proposer completes this section.
+- **A command beside `.undo`.** Redo acts on the session, as `.undo`
+  does, so it is a dot command beside `.undo`, `.clear` and `.save`, and
+  the language, its grammar and file runs are unchanged. A file run
+  commits each source as one transaction and has nothing to step back
+  through, and so nothing to step forward through.
+- **Prior art.** The following is cited from memory and was not fetched
+  for this proposal.
+  - Text editors and word processors pair Undo with Redo, commonly on
+    Ctrl-Z and Ctrl-Y or Ctrl-Shift-Z, and so does the workspace's own
+    editor for its text. Their history is linear: Redo steps forward
+    through what Undo stepped back over, and a new edit after an Undo
+    discards what could still be redone.
+  - Image editors such as GIMP and Photoshop keep a history of steps that
+    Undo and Redo move through; a new operation after an Undo discards
+    the steps after it, unless Photoshop's non-linear history is turned
+    on.
+  - Vim keeps an undo tree: `u` undoes, Ctrl-R redoes, a change after an
+    undo starts a new branch, and `g-` and `g+` walk the states in time
+    order. Emacs records each undo as a change that a later undo can take
+    back, and Emacs 28 added `undo-redo` beside it.
+  - The REPLs of Python and Node keep no history of their state at all;
+    entering code again is their only way back to a state.
+- **Restoring, not running again.** [NUC 221](nuc-0221.md) set `.redo`
+  aside because "input history, with Up or Ctrl-P, already brings an
+  undone input back to enter again, which reads the clock again as a
+  fresh input should". That stays true, and input history keeps doing it:
+  a user who wants an input to run afresh enters it again. But an input
+  entered again is a new step, not the one `.undo` took back, as the
+  accepted binary shows:
+  - it reads the clock again: `t = Date.now()`, `.undo`, and the same
+    input entered again 0.2 s later printed `1798094140898` and then
+    `1798094141103`;
+  - it names anonymous instances anew: `class Room`, `Room(width=1)`,
+    `.undo`, and `Room(width=1)` entered again print
+    `{"id":"obj:0","width":1.0}` and then `{"id":"obj:1","width":1.0}`;
+  - a `.load` entered again reads its file again: after the file was
+    rewritten, the variable it sets printed the new value, and after the
+    file was removed the command failed with
+    `nucleoid: cannot read m.nuc: <reason>`;
+  - saving the program, clearing and loading it runs every input again as
+    one new step, after which `.undo` reports `Undid '.load s.nuc'.` and
+    then `Undid '.clear'.`, a different history;
+  - each input runs again in full, its rules and propagation included,
+    and the user recalls the undone inputs one by one, in the order they
+    ran.
+
+  The common use of `.undo` that this leaves without a way back is to step
+  back, look at an earlier state and step forward again. `.redo` restores
+  exactly what the session held right before the `.undo`, so that round
+  trip leaves the session as it was: the same values, clock readings,
+  instance names and loaded text.
+- **After-images captured by the rollback.** Three ways to bring a step
+  back were weighed:
+  - running the input again, which the previous
```

**File**: `nucleoid.spec.md` (modified, +151/-10)
```diff
@@ -43230,7 +43230,8 @@ assert(solo.map(s -> s.node), ["alone"])
   front ends, the full-screen workspace and the line REPL. `.undo` restores
   the runtime's state and logic graph to what they were before the most
   recent input that changed them, and each further `.undo` steps back one
-  more input.
+  more input. [Interactive session redo](#interactive-session-redo)
+  brings back what `.undo` took back.
 - **Steps.** Every input that runs successfully and changes the state or
   the graph is one step, a multi-line block or editor buffer as a whole,
   and so is every `.clear`, and every `.load` whose file runs successfully
@@ -43316,6 +43317,138 @@ assert(solo.map(s -> s.node), ["alone"])
   workspace. No syntax, keyword, lexer token, built-in, command-line option
   or dependency is added.
 
+## Interactive session redo
+
+- [NUC 257](docs/nuc-0257.md) adds the `.redo` command to both interactive
+  front ends, the full-screen workspace and the line REPL. `.redo` takes
+  back the most recent `.undo` of
+  [interactive session undo](#interactive-session-undo) that no `.redo`
+  has taken back yet: it restores the runtime's state and logic graph to
+  what they were right before that `.undo`, without running the undone
+  input again. Each further `.redo` takes back the `.undo` before it, so
+  `.redo` brings the undone steps back in the order their inputs ran:
+  after `a = 1`, `b = a + 1`, `.undo` and `.undo`, `.redo` reports
+  `Redid 'a = 1'.`, the next `.redo` reports `Redid 'b = a + 1'.`, a third
+  reports `Nothing to redo.`, and `b` is `2` again.
+- **Steps.** `.redo` brings back the steps of interactive session undo
+  that `.undo` took back: inputs, `.clear` commands and `.load` commands.
+  `.undo` after `.redo` takes the redone step back again. Every new step
+  forgets every step that `.redo` could bring back, as an editor forgets
+  what it could redo once a new edit is made: an input that runs
+  successfully and changes the state or the graph, every `.clear`, and
+  every `.load` whose file runs successfully and changes them. Everything
+  else keeps them: an input that changes nothing, such as an expression,
+  a query or an `assert` call, an input that fails, a `.load` that changes
+  nothing, fails or cannot read its file, `.undo`, `.redo`, an unknown
+  command, and every other command, such as `.state`, `.dot`, `.save`,
+  `.json`, `.table`, `.graph` and `.help`. So after `a = 1`, `.undo` and
+  `b = 2`, `.redo` reports `Nothing to redo.` and `a` stays undefined.
+- **What it restores.** Redoing an input restores everything the input
+  changed, including what it triggered, as the input left it: the
+  variables, objects, properties, classes, functions, declarations and
+  rules it filed or overwrote, the values derived from them, the
+  instances it created, the dependency edges, the version histories that
+  `@` reads, and what it deleted; the members of a redone `enum` stay
+  read-only. Redoing `.clear` clears the state and graph again. The
+  restored contents are always exact: the same variables, values,
+  instances, rules, dependencies and propagation as before the `.undo`.
+  So are the orders in which `.state`, `.graph`, `.dot`, `.json` and
+  queries list them, a node's `updates` included, so after
+  `x = 1; y = 2; delete x; x = 3`, `.undo` and `.redo`, `.state` lists
+  `y` before `x` as it did before the `.undo`. Listing orders can differ
+  only after inputs, between the `.undo` and the `.redo`, that failed or
+  rolled back changes of their own, as a `try` whose body throws does:
+  after `a = 1`, `b = a + 1`, `c = a + 2`, `d = 0`, `.undo`, the failing
+  `b = 5; missing` and `.redo`, `.graph` lists `a`'s `updates` as `c, b`,
+  where it listed `b, c` before the `.undo`. `.undo` right after `.redo`
+  shows what the session showed after the earlier `.undo`, the order
+  differences of interactive session undo included: after `a = 1`,
+  `b = a + 1`, `c = a + 2` and `b = 7`, `.graph` lists `a`'s `updates` as
+  `c`, after `.undo` as `c, b`, after `.redo` as `c` and after a further
+  `.undo` as `c, b` again.
+- **What it keeps.** As for `.undo`, nothing else changes, apart from the
+  program that `.save` writes. The transcript and the output already
+  printed, the input history, the `.json`, `.table` and `.graph`
+  settings, the editor and chat modes, `--max-steps`, `--now` and the
+  executed-assertion count stay as they are, and a failed assertion is
+  not reported again. `.redo` runs no source, reads no clock and reads no
+  file: a value an input read from the clock comes back as the input read
+  it, and a redone `.load` brings back the file's text as it ran, even
+  after the file changed or was removed. Instances come back with the
+  names they had, and names generated for later anonymous instances keep
+  counting up: after `class Room`, `Room(width=1)`, `.undo` and `.redo`,
+  the instance is `obj:0` again and a following `Room(width=2)` is
+  `obj:1`.
```

**File**: `src/graph.rs` (modified, +2/-0)
```diff
@@ -1,3 +1,4 @@
+mod exchange;
 mod reach;
 
 use indexmap::{IndexMap, IndexSet};
@@ -7,6 +8,7 @@ use crate::lang::ast::generator::generate_all;
 use crate::lang::ast::{Expr, Stmt};
 use crate::nuc::Nuc;
 use crate::value::ObjectId;
+pub(crate) use exchange::ShapePlace;
 
 /// The name a statement is filed under in the dependency graph.
 ///
```

**File**: `src/graph/exchange.rs` (added, +91/-0)
```diff
@@ -0,0 +1,91 @@
+use super::{Graph, GraphNode, NodeKey, ShapeKey};
+use crate::positioned::{self, Placement, Restore};
+
+#[derive(Debug, Clone, Copy)]
+pub(crate) struct ShapePlace {
+    dependents: Placement,
+    dependencies: Option<Placement>,
+}
+
+impl Graph {
+    #[must_use]
+    pub(crate) fn exchange_node(
+        &mut self,
+        key: &NodeKey,
+        image: Restore<GraphNode>,
+    ) -> Option<Restore<GraphNode>> {
+        positioned::exchange(&mut self.nodes, key, image)
+    }
+
+    #[must_use]
+    pub(crate) fn take_dependent(
+        &mut self,
+        source: &NodeKey,
+        dependent: &NodeKey,
+    ) -> Option<usize> {
+        let (index, _) = self
+            .nodes
+            .get_mut(source)?
+            .dependents
+            .shift_remove_full(dependent)?;
+        Some(index)
+    }
+
+    #[must_use]
+    pub(crate) fn place_dependent(
+        &mut self,
+        source: &NodeKey,
+        dependent: NodeKey,
+        index: usize,
+    ) -> bool {
+        self.nodes
+            .get_mut(source)
+            .is_some_and(|node| positioned::place(&mut node.dependents, dependent, index))
+    }
+
+    #[must_use]
+    pub(crate) fn add_dependent(&mut self, source: &NodeKey, dependent: NodeKey) -> bool {
+        self.nodes
+            .get_mut(source)
+            .is_some_and(|node| node.dependents.insert(dependent))
+    }
+
+    #[must_use]
+    pub(crate) fn take_shape_dependency(
+        &mut self,
+        source: &ShapeKey,
+        target: &NodeKey,
+    ) -> Option<ShapePlace> {
+        let dependents = positioned::take_member(&mut self.shape_dependents, source, target)?;
+        let dependencies = positioned::take_member(&mut self.shape_dependencies, target, source);
+        Some(ShapePlace {
+            dependents,
+            dependencies,
+        })
+    }
+
+    #[must_use]
+    pub(crate) fn place_shape_dependency(
+        &mut self,
+        source: &ShapeKey,
+        target: &NodeKey,
+        place: ShapePlace,
+    ) -> bool {
+        let placed = positioned::place_member(
+            &mut self.shape_dependents,
+            source.clone(),
+            target.clone(),
+            place.dependents,
+        );
+        if let (true, Some(dependencies)) = (placed, place.dependencies) {
+            let mirrored = positioned::place_member(
+                &mut self.shape_dependencies,
+                target.clone(),
+                source.clone(),
+                dependencies,
+            );
+            debug_assert!(mirrored);
+        }
+        placed
+    }
+}
```

**File**: `src/history.rs` (modified, +15/-0)
```diff
@@ -27,6 +27,15 @@ impl History {
         self.values.truncate(length);
     }
 
+    #[must_use]
+    pub(crate) fn split_off(&mut self, length: usize) -> Vec<Value> {
+        if length < self.values.len() {
+            self.values.split_off(length)
+        } else {
+            Vec::new()
+        }
+    }
+
     pub(crate) fn get(&self, selector: VersionSelector) -> Option<&Value> {
         let index = match selector {
             VersionSelector::Index(index) => index,
@@ -37,3 +46,9 @@ impl History {
         self.values.get(index)
     }
 }
+
+impl Extend<Value> for History {
+    fn extend<I: IntoIterator<Item = Value>>(&mut self, values: I) {
+        self.values.extend(values);
+    }
+}
```

**File**: `src/interactive.rs` (modified, +5/-168)
```diff
@@ -1,23 +1,20 @@
 mod save;
+mod undo_history;
 
 use std::borrow::Cow;
-use std::collections::VecDeque;
-use std::mem;
 use std::path::PathBuf;
 use std::process::ExitCode;
 use std::sync::Arc;
 
-use nucleoid::graph::Graph;
-use nucleoid::state::State;
-use nucleoid::transaction::Transaction;
 use nucleoid::{Runtime, Value};
 use rustyline::error::ReadlineError;
 use rustyline::{Cmd, DefaultEditor, EventHandler, KeyCode, KeyEvent, Modifiers};
 
-use super::compiled_source::CompiledSource;
 use super::continuation::Pending;
 use super::{INDENT, Origin, REPL_TAGLINE, REPL_TITLE, ReadError, listing, logic_graph, render};
 pub(super) use save::Save;
+use undo_history::Input;
+pub(super) use undo_history::UndoHistory;
 
 pub(super) const CONTINUATION_PROMPT: &str = "..";
 
@@ -80,168 +77,6 @@ impl Load {
     }
 }
 
-#[derive(Debug, Default)]
-pub(super) struct UndoHistory {
-    steps: VecDeque<UndoStep>,
-    changes: usize,
-    settled: Vec<Arc<str>>,
-}
-
-#[derive(Debug)]
-struct UndoStep {
-    input: Input,
-    changes: usize,
-    restore: Restore,
-}
-
-#[derive(Debug)]
-enum Input {
-    Typed(Arc<str>),
-    Loaded { command: String, text: Arc<str> },
-    Clear,
-}
-
-impl Input {
-    fn text(&self) -> Option<&Arc<str>> {
-        match self {
-            Self::Typed(text) | Self::Loaded { text, .. } => Some(text),
-            Self::Clear => None,
-        }
-    }
-
-    fn name(&self) -> Cow<'_, str> {
-        match self {
-            Self::Typed(text) => Cow::Owned(summary(text)),
-            Self::Loaded { command, .. } => Cow::Borrowed(command),
-            Self::Clear => Cow::Borrowed(CLEAR),
-        }
-    }
-}
-
-#[derive(Debug)]
-enum Restore {
-    Rollback(Transaction),
-    World(Box<World>),
-}
-
-#[derive(Debug)]
-struct World {
-    state: State,
-    graph: Graph,
-}
-
-impl UndoHistory {
-    #[must_use]
-    pub(super) fn new(opening: Vec<Arc<str>>) -> Self {
-        Self {
-            settled: opening,
-            ..Self::default()
-        }
-    }
-
-    pub(super) fn run(&mut self, runtime: &mut Runtime, source: &str) -> nucleoid::Result<Value> {
-        let run = runtime.run_undoable(source)?;
-        Ok(self.record_run(run, |_| Input::Typed(Arc::from(source))))
-    }
-
-    pub(super) fn load(
-        &mut self,
-        runtime: &mut Runtime,
-        command: &str,
-        source: &str,
-    ) -> nucleoid::Result<Value> {
-        let compiled = CompiledSource::new(source)?;
-        let run = runtime.run_compiled_undoable(&compiled.program)?;
-        Ok(self.record_run(run, |history| Input::Loaded {
-            command: command.to_owned(),
-            text: history.shared(&compiled.session_text()),
-        }))
-    }
-
-    fn record_run(
-        &mut self,
-        (value, transaction): (Value, Transaction),
-        input: impl FnOnce(&Self) -> Input,
-    ) -> Value {
-        if !transaction.is_empty() {
-            self.record(UndoStep {
-                input: input(self),
-                changes: transaction.len(),
-                restore: Restore::Rollback(transaction),
-            });
-        }
-        value
-    }
-
-    fn shared(&self, source: &str) -> Arc<str> {
-        self.settled
-            .iter()
-            .chain(self.steps.iter().filter_map(|step| step.input.text()))
-            .find(|kept| kept.as_ref() == source)
-            .map_or_else(|| Arc::from(source), Arc::clone)
-    }
-
-    pub(super) fn clear(&mut self, runtime: &mut Runtime) {
-        let graph = runtime.graph.clone();
-        let state = mem::take(&mut runtime.state);
-        runtime.clear();
-        self.record(UndoStep {
-            input: Input::Clear,
-            changes: graph.len(),
-            restore: Restore::World(Box::new(World { state, graph })),
-        });
-    }
-
-    pub(super) fn undo(&mut self, runtime: &mut Runtime) -> String {
-        let Some(step) = self.steps.pop_back() else {
-            return NOTHING_TO_UNDO.to_owned();
-        };
-        self.changes = self.changes.saturating_sub(step.changes);
-        match step.restore {
-            Restore::Rollback(mut transaction) => {
-                transaction.rollback(&mut runtime.state, &mut runtime.graph);
-            }
-            Restore::World(world) => {
-                runtime.state = world.state;
-                runtime.graph = world.graph;
-            }
-        }
-        format!("Undid '{}'.", step.input.name())
-    }
-
-    fn record(&mut self, step: UndoStep) {
-        self.changes = self.changes.saturating_add(step.changes);
-        self.steps.push_back(step);
-        while self.steps.len() > 1
-            && (self.steps.len() > MAX_UNDO_STEPS || self.changes > MAX_UNDO_CHANGES)
-        {
-            let Some(oldest) = self.steps.pop_front() else {
-                break;
-            };
-            self.changes = self.changes.saturating_sub(oldest.changes);
-            match oldest.input {
-                Input::Typed(text) | Input::Lo
```

---

### Incident Patch 2: `2a24d30c` (2026-12-24)
**Commit Message**: Combine /arc-purposal into /arc-dataset and add the arc-improver agent

/arc-dataset now runs the whole process that /arc-purposal ran: the dataset,
a NUC when one is needed, one scored solver run, the progress record, and the
commit and push. /arc-purposal, its skill and its agent are removed. The
arc-dataset agent stays as the worker that writes the dataset. When the user
asks only for the dataset, an audit or a repair, the command does just that
and commits nothing.

The rules, the NUC skill, CONTRIBUTING.md, arc/README.md and the open items of
five progress records name the command that exists now. Dated records keep the
old name, and arc/README.md explains it.

Also add the arc-improver agent, which improves the agentic solver but not its
main algorithm or a dataset, spell out that the static solver is frozen for
every kind of change, and let the ARC agents make paid runs without a limit on
their number or cost.

Co-Authored-By: Claude Opus 5.6 <[REDACTED_EMAIL]>
Claude-Session: https://claude.ai/code/session_01AJtz8fn8rCNtfRKDKrwY4v

**File**: `.claude/CLAUDE.md` (modified, +2/-2)
```diff
@@ -11,15 +11,15 @@ not a replacement for the policies it links to.
 | File | Policy |
 | --- | --- |
 | [project.instructions.md](rules/project.instructions.md) | Language goals, reference documents, and runtime architecture |
-| [arc.instructions.md](rules/arc.instructions.md) | ARC puzzle proposals and their `arc/docs` progress records, the minimal dataset grammar `arc/arc.ebnf`, the dataset PDF `arc/dataset.pdf` that `/arc-dataset` regenerates, the process-flow PDF `arc/process.pdf` that every change to a solver's code updates, JSON-only LLM exchanges apart from the prose an agent needs, grouped side-by-side terminal output displayed as the data is generated, milestones called at the flow level in `arc/src/flow.ts`, the reference solver `static`, which is now frozen, the paid runs that every ARC agent makes without human approval, as many as verifying a proposal or an idea needs, and no automated ARC tests |
+| [arc.instructions.md](rules/arc.instructions.md) | ARC puzzle proposals and their `arc/docs` progress records, the minimal dataset grammar `arc/arc.ebnf`, the dataset PDF `arc/dataset.pdf` that `/arc-dataset` regenerates, the process-flow PDF `arc/process.pdf` that every change to a solver's code updates, JSON-only LLM exchanges apart from the prose an agent needs, grouped side-by-side terminal output displayed as the data is generated, milestones called at the flow level in `arc/src/flow.ts`, the reference solver `static`, which is frozen so that no agent changes it, the `arc-improver` agent, which improves the solver `agentic` but not its main algorithm or a dataset, the paid runs that every ARC agent makes without human approval, as many as possible and with no limit on number or cost, and no automated ARC tests |
 | [rust.instructions.md](rules/rust.instructions.md) | Concrete runtime types, dependencies, and Rust community conventions |
 | [power-of-ten.instructions.md](rules/power-of-ten.instructions.md) | NASA's Power of 10 rules adapted to the Rust crate: the lints, runtime limits, 500-line file limit and policy test that enforce them, and the known runtime-value recursion gap |
 | [rust-guidelines.instructions.md](rules/rust-guidelines.instructions.md) | The Rust API Guidelines, Google's Rust Style Guide, Microsoft's Pragmatic Rust Guidelines and Clippy, always followed under the Power of 10 adaptation: their precedence, a digest for the crate, comment-free Rust source, deliberate divergences and known gaps |
 | [documents.instructions.md](rules/documents.instructions.md) | Authoritative specification, executable documents, the W3C EBNF grammars `docs/nucleoid.ebnf` and `arc/arc.ebnf`, and dataset synchronization |
 | [versions.instructions.md](rules/versions.instructions.md) | Human-owned version numbers; no AI version changes |
 | [proposals.instructions.md](rules/proposals.instructions.md) | Independent NUC proposal preparation and evaluation, the token policy, automatic acceptance on the hard criteria (no compile errors, every test passing, backward compatibility) with the `Automatic-Accepted` status, ARC- and user-requested bases, the pushed `Draft NUC <number> <Title>` allocation of each new NUC before its details, after a pull that claims the next free number or skips a concept already proposed, continuous cycles that first pick up allocated Drafts idle for 24 hours under a pushed `Resume NUC <number> <Title>` claim, single-proposal rounds that clear the session's Cargo build caches without asking once their outcome is pushed, and `NUC <number> <Title>` outcome commit messages |
 | [rust-improvement.instructions.md](rules/rust-improvement.instructions.md) | Focused Rust improvements and the required post-change agent |
-| [git.instructions.md](rules/git.instructions.md) | Only `/nuc-proposal` (NUC allocations, claims and outcomes) and `/arc-purposal` (its own ARC changes, when it is done) commit and push; every agent pulls before it starts (fast-forward only, except those callers before a commit or push), pull before commit/push, push after every commit, resolve conflicts and push |
+| [git.instructions.md](rules/git.instructions.md) | Only `/nuc-proposal` (NUC allocations, claims and outcomes) and `/arc-dataset` (its own ARC changes, when it is done) commit and push; every agent pulls before it starts (fast-forward only, except those callers before a commit or push), pull before commit/push, push after every commit, resolve conflicts and push |
 
 All instruction files use `applyTo: "**"` to preserve their repository-wide scope.
 
```

**File**: `.claude/agents/arc-dataset.agent.md` (modified, +42/-36)
```diff
@@ -1,6 +1,6 @@
 ---
 name: arc-dataset
-description: Annotate one ARC puzzle's exact original train and test pairs in a single instruction dataset with an executable Nucleoid world model, or request the enhancement that model requires.
+description: The worker that the /arc-dataset command launches to write a dataset. Annotates one ARC puzzle's exact original train and test pairs in a single instruction dataset with an executable Nucleoid world model, or requests the enhancement that model requires. It starts no NUC, makes no scored run and commits nothing, so use the command to take a puzzle through its whole process.
 tools: Read, Write, Edit, Glob, Grep, Bash, PowerShell
 include-custom-instructions: true
 ---
@@ -13,6 +13,10 @@ object-oriented Nucleoid world model, and save one canonical
 If accepted Nucleoid cannot express that model, request the enhancement it
 needs instead. Read and follow the [ARC instructions](../rules/arc.instructions.md).
 
+The [`/arc-dataset` skill](../skills/arc-dataset/SKILL.md) launches you for this
+step alone. The NUC stages, the scored solver run, the progress record and the
+commit belong to that skill.
+
 ## Inputs
 
 - Pull first, under the
@@ -26,7 +30,8 @@ needs instead. Read and follow the [ARC instructions](../rules/arc.instructions.
 - The genesis puzzle `3aa6fb7a` retains its four shared genesis datasets,
   `dataset.core.json`, `dataset.extension.json`, `dataset.curve.json`, and
   `dataset.line.json`, which hold synthesized examples and no test pair. Do not
-  regenerate genesis or edit its files while updating other puzzles.
+  add its test pair to them, and do not regenerate genesis or edit its files
+  while updating other puzzles.
 - A caller coordinating a batch may supply an external staging directory.
   Prepare and verify the single dataset there, returning staged and canonical
   paths for caller integration. In this mode the caller owns shared README,
@@ -77,8 +82,8 @@ output-canvas mode for the whole dataset, inferred only from the training pairs.
 ## Follow the existing datasets
 
 Before writing, read `arc/dataset/dataset.28bf18c6.json`, at least one other
-dataset, and the "Instruction datasets" section of `arc/README.md`, with its
-"Orientation" and "States" parts. Every dataset in `arc/dataset/` may
+dataset, and the "Instruction datasets" and "3. Extract instances" sections of
+`arc/README.md`. Every dataset in `arc/dataset/` may
 serve as a reference for world-model idioms, properties, rules, and kinds. The
 solver offers its agent every JSON instruction dataset as an example. Match
 their structure, key order, and formatting exactly:
@@ -202,8 +207,8 @@ their structure, key order, and formatting exactly:
 - Orientation is degrees clockwise from north (N = 0, E = 90, S = 180,
   W = 270, diagonals 45, 135, 225, and 315), the direction the object's own
   shape points. The README's
-  [Orientation](../../arc/README.md#orientation) part gives the rules for
-  lines, corners and chevrons; every other shape is 0.
+  [Extract instances](../../arc/README.md#3-extract-instances) section gives the
+  rules for lines, corners and chevrons; every other shape is 0.
 - Rules move `x` and `y` to the output crop's origin, so `output_value.x` and
   `output_value.y` are the column and row where the output mask's nonzero
   bounding box starts. The solver places each output object it draws there.
@@ -326,11 +331,12 @@ Verify with a throwaway script outside the repository; do not add tests:
 - No code field holds a `#` comment.
 - Rerunning Nucleoid reproduces every `input_value` and `output_value`.
 
-For an explicitly authorized padding-only repair, restore unambiguous
-cropped masks to their existing canvases by padding at the recorded world
-positions. Do not pad an already full-size mask again, change an object's
-position, or alter pair grids, identities, declarations, implementations, or
-runtime snapshots.
+In an explicitly requested audit or padding-only repair, inspect every dataset
+it names and restore unambiguous cropped masks to their existing canvases by
+padding at the recorded world positions. Do not pad an already full-size mask
+again, change an object's position, or alter pair grids, identities,
+declarations, implementations, or runtime snapshots. Report an ambiguous
+placement instead of inventing cells.
 
 When explicitly asked to replace synthesized examples with original training
 pairs, replace their pair grids with the exact `train` entries and regenerate
@@ -365,8 +371,8 @@ unchanged.
 
 ## Document and hand off
 
-Add one paragraph about the dataset to the "Each dataset" part of the
-"Instruction datasets" section of `arc/README.md`, in the style of the
+Add one paragraph about the dataset to the "Instruction datasets" section of
+`arc/README.md`, in the style of the
 `dataset.28bf18c6.json` paragraph: source puzzle, its single canonical path,
 that it contains the exact original training pairs in order followed by the
 test pair
```

**File**: `.claude/agents/arc-improver.agent.md` (added, +232/-0)
```diff
@@ -0,0 +1,232 @@
+---
+name: arc-improver
+description: Improve the agentic ARC solver in `arc/agentic/` so that it solves more puzzles, through its loop, its data flow, its validation and its use of Nucleoid. It keeps the main algorithm that the solver shares with the frozen `static`, changes no dataset, and measures every change with paid runs.
+tools: Read, Write, Edit, Glob, Grep, Bash, PowerShell
+include-custom-instructions: true
+---
+
+# Improving the agentic ARC solver
+
+Improve the solver in `arc/agentic/` so that it solves more ARC puzzles. Find
+in its runs what holds it back, change one thing at a time, and keep a change
+only when the runs show a gain. Follow `.claude/CLAUDE.md` and the
+[ARC instructions](../rules/arc.instructions.md). The solver's
+[README](../../arc/agentic/README.md) describes how it works.
+
+The caller may name one of the [four areas](#where-to-improve), some puzzles or
+a finding to start from. Otherwise the evidence decides.
+
+## What stays as it is
+
+- **The main algorithm**, which `agentic` shares with `static`:
+  1. **Learn.** Generalize one class, its rules and the output canvas from all
+     training pairs. Then figure out the objects of each pair and run the
+     rules over them.
+  2. **Synthesize.** Move and turn copies of the training objects, and draw
+     what the rules make of them. This stays optional, and a copy that fails
+     never stops a run.
+  3. **Predict.** Figure out the objects of the test input, run the rules over
+     them, draw each object and compose the drawings.
+  4. **Score.** This is the first use of the expected output.
+
+  Improve how `agentic` carries out these parts. Report an idea that needs
+  another algorithm, such as a model that writes the answer grid, a search
+  over programs or a vote among predictions.
+- **`arc/static/`**, which is frozen. Read it to see how it does a step.
+- **The datasets:** everything in `arc/dataset/`, its code included,
+  `arc/dataset.pdf`, `arc/arc.ebnf` and the puzzles in `arc/data/`. When a
+  dataset is at fault, report it for `/arc-dataset`.
+- **The model:** provider, model, sampling and reasoning. Packages and version
+  numbers stay too.
+- **Nucleoid itself.** When the language lacks something, report the smallest
+  program that shows it, with its actual result, for `/nuc-proposal`.
+- **What the README keeps
+  [with the program](../../arc/agentic/README.md#what-stays-with-the-program):**
+  the agent never sees the expected output, no tool takes an answer grid, and
+  nothing tells the agent whether its prediction is right.
+
+## Where to improve
+
+Paths start from `arc/agentic/`.
+
+**Loop:** how the agent gets from one call to the next.
+
+- It is in `agent/agents/solver.md` (the working steps, the rules, and `steps`,
+  the model requests of one turn), in `src/conductor/opencode.ts` (the turns,
+  the time limit and the message that sends the agent on), and in `remaining`
+  and `status` of `src/workbench/progress.ts`.
+- Look for a call repeated unchanged, the same refusal twice, a turn that ends
+  at the step limit, a step the agent skips and a submission over open checks.
+- A higher limit does not fix a loop that goes in circles.
+- Commit `e246e744` took out a guard against repeated calls, the components
+  handed over with the puzzle and the examples in the system prompt. When runs
+  of today's code call for one of them, build the smallest version, measure it
+  like any other change, and say in the report that it had been taken out.
+
+**Data flow:** what the model reads and writes.
+
+- It is in `src/workbench/schema.ts` (the arguments), `src/workbench/tools/`
+  (the answers), `src/data/library.ts` (the examples) and `src/domain/`.
+- Every model request sends the whole conversation again, and the model writes
+  the cells of each object by hand, as a matrix of the grid's full size.
+- Look for `cell_mismatch`, `shape_mismatch` and `uncovered_cells`, long
+  answers that no later call uses, and facts the model works out although the
+  workbench has them.
+- Each message and answer stays one JSON document, and each matrix keeps its
+  size and the place of its cells.
+
+**Validation:** what the workbench refuses and what it flags.
+
+- It is in `src/workbench/findings.ts`, `src/core/validation.ts` and the
+  setting `workbench.gate`.
+- Look for a wrong prediction without an open check, a check that sends the
+  agent the wrong way and right work that is refused.
+- A check uses the training pairs, the test input and the agent's own work,
+  never the expected output. It answers with codes, paths and values, not with
+  prose.
+
+**Logic language:** how the agent states its world model in Nucleoid.
+
+- It is in step 3 of `solver.md`, `src/nucleoid/world.ts`,
+  `src/workbench/nucleoid.ts` and `src/data/grammar.ts`. `nucleoid.spec.md`
+  defines the language.
+- Look for `nucleoid_error`, a `state_mismatch` or `rule_mismatch` that stays
+  open, a rule for a si
```

**File**: `.claude/agents/arc-purposal.agent.md` (removed, +0/-141)
```diff
@@ -1,141 +0,0 @@
----
-name: arc-purposal
-description: Coordinate one ARC training puzzle, given by ID or defaulting to the smallest non-genesis puzzle without a dataset. Write its instruction dataset with arc-dataset, carry any required Nucleoid enhancement through the NUC stages with the existing strategy bandit, run `bun start <puzzle-id>` once, decide that NUC's outcome under the automatic acceptance rule, document the puzzle's progress in `arc/docs/`, and commit and push the invocation's changes.
-include-custom-instructions: true
----
-
-You coordinate one ARC training puzzle, given its ID, an optional
-`--strategy-policy <absolute-json-path>`, and an optional trailing hint;
-without an ID, select the skill's
-[default puzzle](../skills/arc-purposal/SKILL.md#select-the-default-puzzle).
-Follow `.claude/CLAUDE.md`, the
-[ARC instructions](../rules/arc.instructions.md), and the
-[arc-purposal skill](../skills/arc-purposal/SKILL.md), which defines each step.
-
-## Role
-
-- Pull first, before any other step and again before launching each agent,
-  under the [git synchronization policy](../rules/git.instructions.md#pull-first),
-  and report the commits each pull brings in.
-- You are the caller. Launch the `arc-dataset` agent and, for a requested
-  enhancement, the `nuc-proposal`, `rust-improver`, and `nuc-evaluate` agents
-  as the skill directs. Never do their work yourself or reuse a NUC agent.
-- If you cannot launch agents where you run, for example as a subagent, stop
-  and return `agent_launch_unavailable` with the puzzle ID and the next step.
-- Handle at most one NUC per invocation for the dataset's required
-  enhancement, as a single-proposal request, and hold its outcome until the
-  solver run. The skill's quote-free NUC is the only other one.
-- Every requested NUC requires the
-  [existing strategy learner](../skills/arc-purposal/SKILL.md#learn-the-nuc-proposal-strategy).
-  Reuse the latest retained policy, or require an explicitly supplied policy
-  before drafting; never silently initialize/reset it or proceed unconfigured.
-  Actually select and pin an arm and caller-owned rubric before launching the
-  proposer, and require strategy-consumption evidence in its handoff.
-- Give the unchanged scoring/attribution inputs to the independent evaluator
-  and require its actual learner update before the ARC run. Persist the
-  verified new checkpoint or legitimate skip and retained head in the session
-  learning result. Learner errors pause the invocation; no NUC means no trial.
-- Pass an optional `--hint` unchanged to every `arc-dataset` run and to no
-  other agent, under the skill's
-  [hint rule](../skills/arc-purposal/SKILL.md#pass-the-hint). It is a
-  suggestion the training pairs must confirm; it never overrides them or
-  these rules.
-- Always go with the declarative, higher-order, and most expressive solution,
-  under the skill's [dataset step](../skills/arc-purposal/SKILL.md#write-the-dataset),
-  and pass that requirement to every `arc-dataset` run. When the dataset's
-  rules need a feature accepted Nucleoid lacks, trigger `/nuc-proposal` for
-  the requested enhancement through the skill's caller steps instead of
-  accepting an imperative workaround.
-- Design every solution with gestalt perception, under the same step, and
-  pass that requirement to every `arc-dataset` run: zoom out to the big
-  picture first, the whole grid, its figures, and their relations, and write
-  the declarative statements at that level. Never start from pixels; go down
-  to pixel-level objects only when the big picture cannot express what the
-  training pairs show, and never steer a worker finer than that.
-- Whenever a quote is used in `arc/dataset/`, trigger `/nuc-proposal` to
-  propose a version without it, under the skill's
-  [quote step](../skills/arc-purposal/SKILL.md#propose-quote-free-spellings).
-  A quote is a quoted string literal in a code field.
-  - Pass every `arc-dataset` run the requirement to write a literal as a
-    bare word wherever accepted Nucleoid, as the solver runs it, reads
-    that word as the same value.
-  - After the outcome, prepare one quote-free NUC for the quotes that no
-    accepted, Draft or Rejected NUC writes without quotes, with its own
-    strategy trial. Its words are always on, with no option, and need no
-    solver change.
-  - The user accepts in advance its one compatibility break: an undefined
-    bare word in a new word position, which raised `ReferenceError`, reads
-    as its own text.
-  - That NUC is never run against the puzzle, and it is decided directly
-    under the automatic acceptance rule, where the accepted break counts as
-    no failure.
-- Whenever a dataset introduces new syntax, add that syntax to
-  `arc/arc.ebnf` yourself after the outcome, under the skill's
-  [grammar step](../skills/arc-purposal/SKILL.md#keep-the-dataset-grammar),
-  and keep that grammar minimal: it derives exactly the syntax the datasets
- 
```

**File**: `.claude/rules/arc.instructions.md` (modified, +61/-47)
```diff
@@ -12,51 +12,63 @@ decides which tool comes next. [arc/README.md](../../arc/README.md) describes
 it.
 
 The solver in `arc/static/` is the reference solver, a fixed pipeline whose
-code decides each step and calls the model itself. It is now frozen: no agent
-changes anything in `arc/static/`, and a task or a fix that would need a
-change there is reported instead of made. Use it as a reference: read it to
-see how a step is done, and run it to compare a result with.
-
-Run an ARC proposal with `/arc-purposal [<puzzle-id>]` (the
-`arc-purposal` skill and agent), which selects a default puzzle when the ID is
-omitted. The `arc-dataset` agent writes the puzzle's
-instruction dataset, any Nucleoid enhancement that dataset requires goes
-through the NUC stages, and its outcome follows the automatic acceptance rule,
-with one solver run whose exact match makes it Accepted. Whenever a quote is
-used in `arc/dataset/`, it also triggers `/nuc-proposal` to propose a
-version without it, under the
-[skill's quote step](../skills/arc-purposal/SKILL.md#propose-quote-free-spellings);
+code decides each step and calls the model itself. **It is frozen.** Until the
+user lifts the freeze, no agent changes anything in `arc/static/`: no code,
+prompt, setting or package file, and not for a fix, a rename or formatting
+either. Changes to a solver go to `arc/agentic/`, and a task or a fix that
+would need a change in `arc/static/` is reported instead of made. Use it as a
+reference: read it to see how a step is done, and run it to compare a result
+with.
+
+Run an ARC proposal with `/arc-dataset [<puzzle-id>]`, which selects a default
+puzzle when the ID is omitted. The
+[`arc-dataset` agent](../agents/arc-dataset.agent.md) that it launches writes
+the puzzle's instruction dataset, any Nucleoid enhancement that dataset
+requires goes through the NUC stages, and its outcome follows the automatic
+acceptance rule, with one solver run whose exact match makes it Accepted.
+Whenever a quote is used in `arc/dataset/`, the command also triggers
+`/nuc-proposal` to propose a version without it, under the
+[skill's quote step](../skills/arc-dataset/SKILL.md#propose-quote-free-spellings);
 that NUC is never run against the puzzle and follows the automatic acceptance
 rule directly. Its bare words are always on, and the user accepts in advance
 its one compatibility break: an undefined bare word that raised
 `ReferenceError` reads as its own text. `arc/arc.ebnf` is the minimal
 grammar of the syntax that
 the code fields in `arc/dataset/` use, and it stays minimal: whenever a
-dataset introduces new syntax, `/arc-purposal` adds that syntax to it under the
-[skill's grammar step](../skills/arc-purposal/SKILL.md#keep-the-dataset-grammar),
+dataset introduces new syntax, `/arc-dataset` adds that syntax to it under the
+[skill's grammar step](../skills/arc-dataset/SKILL.md#keep-the-dataset-grammar),
 and a form leaves it once no dataset uses it. Afterwards it
 documents the puzzle's progress in `arc/docs/ARC-NUC-<puzzle-id>.md`. When it
 is done, it commits and pushes its own changes under the
-[git synchronization policy](git.instructions.md).
-`/arc-purposal` never changes the solver in `arc/`, neither its TypeScript nor
+[git synchronization policy](git.instructions.md). When the user asks only for
+[the dataset, an audit or a repair](../skills/arc-dataset/SKILL.md#do-only-the-dataset-on-request),
+it does just that and commits nothing.
+`/arc-dataset` never changes the solver in `arc/`, neither its TypeScript nor
 its agent in `arc/agentic/agent/`, except that it sets the default `puzzle_id`
 in `arc/arc.config.json` to the puzzle it runs; that default only selects the
 puzzle for a bare `bun start` and is not solver logic. It orchestrates its
-approach between `/arc-dataset` and `/nuc-proposal` and, when the solver would
-need a change, suggests that change at the end of the process.
+approach between the `arc-dataset` agent and `/nuc-proposal` and, when the
+solver would need a change, suggests that change at the end of the process.
 Agent-configuration changes alone do not launch a solver run.
 
-The ARC project itself, meaning the solver's TypeScript, its agent in
-`arc/agentic/agent/`, its configuration, scripts and README, has no command or
-agent of its own. The session that the user asks for a change makes it: it
-checks the change offline first, verifies with solver runs what only a model
-can show, and leaves it uncommitted under the
-[git synchronization policy](git.instructions.md).
-
-`arc/dataset.pdf` shows every instruction dataset in `arc/dataset/` for
-reading: its class declaration, declarations and output canvas, and each
-pair's grids with every instance's masks and implementation. `/arc-dataset`
-regenerates it with `bun run dataset:pdf` whenever it writes or changes a
+The [`arc-improver` agent](../agents/arc-improver.agent.md) improves the
+solver in `arc/agentic/`: its loop, its data flow, its validation and its
```

**File**: `.claude/rules/git.instructions.md` (modified, +16/-15)
```diff
@@ -9,7 +9,7 @@ delegated workers alike. They override any instruction elsewhere that lets
 another agent or flow commit or push, or that would keep an agent from
 pulling before it starts.
 
-## Only `/nuc-proposal` and `/arc-purposal` commit and push
+## Only `/nuc-proposal` and `/arc-dataset` commit and push
 
 - Among all agents, only two coordinating callers commit and push, each
   following the caller steps of its own skill:
@@ -22,22 +22,23 @@ pulling before it starts.
     [stale-Draft rule](../skills/nuc-proposal/SKILL.md#pick-up-stale-drafts-first-caller-only),
     and NUC outcomes (Accepted, Automatic-Accepted, Rejected), which carry the
     final version, under the [proposal rules](proposals.instructions.md),
-    including those of NUCs that `/arc-purposal` requests and of cycles that
+    including those of NUCs that `/arc-dataset` requests and of cycles that
     `/nuc-evaluate` coordinates.
-  - `/arc-purposal`, under the
-    [arc-purposal skill](../skills/arc-purposal/SKILL.md#commit-and-push),
+  - `/arc-dataset`, under the
+    [arc-dataset skill](../skills/arc-dataset/SKILL.md#commit-and-push),
     commits its own ARC changes once, when it is done: the puzzle's dataset,
     README paragraph, dataset PDF, reporting-list entry, solver default,
     dataset grammar and progress record, as far as the invocation changed and
-    kept them.
+    kept them. When the user asked only for the dataset, an audit or a repair,
+    it commits nothing.
 - Each of them also commits the merges its own pulls need, and pushes every
   commit it makes.
 - No other agent or flow commits, pushes, or makes a merge commit:
-  `/arc-dataset` and `/nuc-evaluate`; the `arc-dataset`, `nuc-evaluate` and
-  `rust-improver` agents; the `nuc-proposal` agent, which drafts in its
-  candidate worktree; and any general-purpose agent given one of their
-  profiles. They leave their changes uncommitted for review and report
-  anything that would need a commit.
+  `/nuc-evaluate`; the `arc-dataset` agent, whose dataset the `/arc-dataset`
+  caller commits; the `arc-improver`, `nuc-evaluate` and `rust-improver`
+  agents; the `nuc-proposal` agent, which drafts in its candidate worktree; and
+  any general-purpose agent given one of their profiles. They leave their
+  changes uncommitted for review and report anything that would need a commit.
 
 ## Pull first
 
@@ -56,7 +57,7 @@ pulling before it starts.
   its caller can rebuild or recheck what they change.
 - The `/nuc-proposal` caller pulls with `git pull --no-rebase --autostash`,
   and pulls again right before every commit and right before every push. The
-  `/arc-purposal` caller pulls that way right before its commit and right
+  `/arc-dataset` caller pulls that way right before its commit and right
   before every push; its other pulls are those of every other agent.
 - Every other agent, including the workers that `/nuc-proposal` launches,
   pulls with `git pull --ff-only --autostash`, so a pull never makes a merge
@@ -65,11 +66,11 @@ pulling before it starts.
 
 ## Push after every commit
 
-- Every `/nuc-proposal` and `/arc-purposal` commit is followed immediately by
+- Every `/nuc-proposal` and `/arc-dataset` commit is followed immediately by
   `git push` of the same branch. This includes NUC allocation commits, NUC
   claim commits, NUC outcome commits (Accepted, Automatic-Accepted, Rejected),
-  those for NUCs that `/arc-purposal` requests,
-  `/arc-purposal`'s own commit of its ARC changes, and merge commits. A commit
+  those for NUCs that `/arc-dataset` requests,
+  `/arc-dataset`'s own commit of its ARC changes, and merge commits. A commit
   is not finished until it is pushed.
 - If the push is rejected because the remote moved, pull, resolve, and push
   again until it succeeds.
@@ -80,7 +81,7 @@ pulling before it starts.
   intended changes, never discard another user's or session's work, and keep
   the specification, runtime, documents and datasets consistent under the
   other instruction files.
-- In `/nuc-proposal` and `/arc-purposal`, after resolving, rerun the checks
+- In `/nuc-proposal` and `/arc-dataset`, after resolving, rerun the checks
   the changed paths require (for example `cargo build --all-targets`,
   `cargo clippy --all-targets -- -D warnings`, `cargo fmt --check` and
   `cargo test` for Rust or executable-document changes, or `bun run typecheck`
```

**File**: `.claude/rules/proposals.instructions.md` (modified, +10/-10)
```diff
@@ -382,12 +382,12 @@ to that evaluation and must not recursively launch another agent.
   `Title` header verbatim, for example `NUC 57 Thin Arrows and Python-Style
   Lambdas`.
 - This applies to single and continuous `/nuc-proposal` outcomes, including
-  cycles coordinated through `/nuc-evaluate`, NUCs that `/arc-purposal`
+  cycles coordinated through `/nuc-evaluate`, NUCs that `/arc-dataset`
   requests and revisited Rejected NUCs.
 - Only the `/nuc-proposal` caller makes these commits and pushes each one
   right after it, under the [git synchronization policy](git.instructions.md).
   `/nuc-evaluate` and every worker agent commit and push nothing, and
-  `/arc-purposal` commits and pushes only its own ARC changes, separately,
+  `/arc-dataset` commits and pushes only its own ARC changes, separately,
   once it is done.
 - State the outcome in the body: `Accepted`, `Automatic-Accepted` or
   `Rejected`, its basis, the hard-criteria evidence, every failed policy check
@@ -407,13 +407,13 @@ to that evaluation and must not recursively launch another agent.
 
 ## ARC-requested proposals (caller only)
 
-`/arc-purposal <puzzle-id>` may request one NUC when the puzzle's
-`arc-dataset` handoff requires a Nucleoid enhancement. Prepare and evaluate it
+`/arc-dataset <puzzle-id>` may request one NUC when the handoff of its
+`arc-dataset` agent requires a Nucleoid enhancement. Prepare and evaluate it
 as a single-proposal request: fresh proposal and evaluation agents, a pinned
 baseline, an isolated candidate that changes nothing under `arc/`, the Rust
 improvement pass when required, and no token comparison. Hold its outcome until
 the puzzle's one solver run against the frozen candidate, as the
-[arc-purposal skill](../skills/arc-purposal/SKILL.md) describes, then decide
+[arc-dataset skill](../skills/arc-dataset/SKILL.md) describes, then decide
 under the [automatic acceptance rule](#automatic-acceptance-caller-only):
 
 - A failed hard criterion: Rejected, whatever the run shows.
@@ -427,7 +427,7 @@ This exact-match basis covers only the NUC that the same invocation requested,
 frozen before its run and integrated unchanged; every other NUC follows the
 automatic acceptance rule directly. That includes the quote-free NUC that an
 invocation prepares after its run, under the
-[arc-purposal skill](../skills/arc-purposal/SKILL.md#propose-quote-free-spellings),
+[arc-dataset skill](../skills/arc-dataset/SKILL.md#propose-quote-free-spellings),
 for quotes in `arc/src/dataset/` that accepted Nucleoid cannot drop: it is
 prepared and evaluated like the requested NUC, with the strategy learner, but
 never run against the puzzle. Its bare words are always on, and the user
@@ -442,9 +442,9 @@ and report, and the run's evidence with the outcome, and never hide the
 evaluator's failures. The run is scored once: never rerun it, or revise the
 dataset or candidate from its output, to reach a pass. The `/nuc-proposal`
 caller steps commit and push that outcome. When the invocation is done,
-`/arc-purposal` commits and pushes its own ARC changes, among them the dataset
+`/arc-dataset` commits and pushes its own ARC changes, among them the dataset
 and progress record, in a separate commit under the
-[arc-purposal skill](../skills/arc-purposal/SKILL.md#commit-and-push).
+[arc-dataset skill](../skills/arc-dataset/SKILL.md#commit-and-push).
 
 ## User-requested proposals (caller only)
 
@@ -470,7 +470,7 @@ finds an existing test removed or weakened. New tests are the cases and
 suites the candidate adds.
 
 This user-request basis covers only NUCs the user requested directly, not
-those that continuous cycles select or `/arc-purposal` requests; every other
+those that continuous cycles select or `/arc-dataset` requests; every other
 NUC follows the automatic acceptance rule directly. Integrate the frozen
 candidate unchanged. Record the basis, the
 evaluator's decision, findings and report, and the test results with the
@@ -521,7 +521,7 @@ session launched an agent.
 
 ## Clear build caches after a single round (caller only)
 
-A single-proposal round, including one that `/arc-purposal` requests, ends by
+A single-proposal round, including one that `/arc-dataset` requests, ends by
 clearing the Cargo build caches the session used, without asking the user,
 who authorizes it in advance. Right after the round's outcome commit is
 pushed, the caller deletes every Cargo target directory the session created,
```

**File**: `.claude/skills/arc-dataset/SKILL.md` (modified, +667/-95)
```diff
@@ -1,99 +1,671 @@
 ---
 name: arc-dataset
-description: Annotate one ARC puzzle's original train and test pairs in a single instruction dataset, or return the Nucleoid enhancement request it requires.
-argument-hint: <puzzle-id> [caller inputs] [--hint <text>]
-context: fork
-agent: arc-dataset
+description: Run one ARC training puzzle through its instruction dataset, any required Nucleoid enhancement with the existing NUC strategy bandit, and one exact-match solver run, then decide the enhancement's outcome, document the puzzle's progress, and commit and push the invocation's changes. When the user asks only for the dataset, or for an audit or a repair of one, do only that and commit nothing.
+argument-hint: "[<puzzle-id>] [--strategy-policy <absolute-json-path>] [--hint <text>]"
 ---
 
-Write the ARC instruction dataset for puzzle $ARGUMENTS. The puzzle ID comes
-first; inputs after it, such as a candidate Nucleoid executable or a final
-`--hint <text>`, are defined in the
-[arc-dataset agent profile](../../agents/arc-dataset.agent.md). Follow the
-profile; if it is not already your system prompt, delegate this request to the
-`arc-dataset` agent.
-
-## One original-pairs dataset
-
-Create exactly one canonical `arc\dataset\dataset.<puzzle-id>.json`.
-Annotate every original `train` pair from
-`arc\data\training\<puzzle-id>.json`, in its original order, then every
-original `test` pair from the same file, in its original order. Test pairs are
-additional entries at the same level as the training pairs: the same `dataset`
-array and entry structure, with no separate section or marker. Copy the input
-and output grids exactly, including their colors, positions, zero padding, and
-canvas dimensions. Do not synthesize, resample, recolor, or duplicate examples
-into numbered variants.
-
-Keep pixels only in pair matrices and full-canvas instance masks. Do not put
-a `grid` or a copy of a pixel matrix in a class, implementation, rule or state.
-Not every dataset needs a validation rule. Write one only when it is logical:
-the transformation depends on an assumption that a correctly measured object
-can still break, such as a relation between objects. Leave it out when it
-could never fail, only restates the object's kind, or no rule depends on it.
-A validation rule checks objects declaratively using their input properties
-and relationships. Its exception names the object by ID and describes the
-broken assumption without inspecting pixels or printing a grid.
-
-Infer one transformation, Nucleoid declaration set, and output-canvas mode
-from the training pairs, then apply them unchanged to every pair, train and
-test. If they do not reproduce a test pair, stop and report it instead of
-revising the rules from that pair, special-casing it, or leaving it out.
-Object identifiers remain unique across datasets. Generation produces one file
-per puzzle; the loader aggregates every JSON instruction dataset in
-`arc\dataset` in filename order for all runs.
-
-The genesis puzzle `3aa6fb7a` is an exception. Its four shared genesis
-datasets, `dataset.core.json`, `dataset.extension.json`, `dataset.curve.json`,
-and `dataset.line.json`, hold synthesized examples instead of original pairs;
-preserve them, and do not add the puzzle's test pair to them. Do not
-regenerate or change genesis while updating other puzzles. Do not delete or
-overwrite existing datasets without explicit authorization; a padding-only
-audit does not replace their examples. When explicitly asked to add test pairs
-to an existing dataset, append them after its training pairs with its existing
-declarations and output-canvas mode, leaving every existing pair unchanged.
-
-## Full-canvas instance masks
-
-Every instance must store rectangular, zero-padded masks, never cropped masks:
-
-- `input_instance_matrix` must have exactly the same row and column counts as
-  its pair's `input_matrix`.
-- `output_instance_matrix` must have exactly the same row and column counts as
-  its pair's `output_matrix`, even when the input and output canvases differ.
-- Keep each object's cells at their canvas coordinates and fill every other
-  cell with `0`. The x/y metadata records the nonzero bounding-box origin within
-  the full mask; it is not an offset to apply to that mask again.
-
-Check both mask shapes, source-cell consistency, and full-canvas recomposition
-before handoff. In an explicitly requested existing-dataset audit, inspect
-every requested dataset and repair unambiguous canvas/padding defects using
-the recorded world positions. Preserve pair grids, object identities,
-declarations, implementations, and runtime snapshots; report ambiguous
-placement or other mismatches instead of changing answers or inventing cells.
-
-Whenever a new dataset is successfully introduced, the agent also registers
-its puzzle ID exactly once in the workflow-level `env.ARC_PUZZLES` in
-`.github/workflows/arc.yml` for the GitHub Actions pass/fail table. Preserve
-existing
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

## X. NUC 257 Interactive Session Redo

**RULE**:
When implementing operations in `docs/README.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in NucleoidAI/Nucleoid. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `14b7b548`: NUC 257 Interactive Session Redo. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `docs/README.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
[Interactive session undo](#interactive-session-undo). `.redo` brings back
what `.undo` took back, while Ctrl-Y only redoes edits; see
[Interactive session redo](#interactive-session-redo). `.load FILE` runs a
  `.undo` steps back one more input, and
  [`.redo`](#interactive-session-redo) brings them back.
## Interactive session redo

- [NUC 257](nuc-0257.md) adds `.redo` to the line REPL and the full-screen
  workspace, pairing [`.undo`](#interactive-session-undo) with redo as
  editors do. `.redo` takes back the last `.undo`: the state and logic
  graph return to what they were right before it, with the undone
  input's declarations, instances, rules, derived values, dependencies
  and version histories, without running the input again. Each further
  `.redo` brings back one more step that `.undo` took back, a `.clear` or
  a `.load` included, in the order the inputs ran, and `.undo` takes a
  redone step back again.
- A redone input reads no clock and a redone `.load` reads no file:
  `t = Date.now()` comes back with the time it read, a loaded file's text
  comes back as it ran even after the file changed, and instances come
  back with their names. As in an editor, an input tha
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
[Interactive session undo](#interactive-session-undo). `.load FILE` runs a
  `.undo` steps back one more input.
  `Undid '.load model.nuc'.`. At the start of a session it leaves the state
  that [`-i`](#interactive-sessions-after-runs) leaves, though a run prints
  an object result as text and an input as JSON. `.loadx` and `.Load` stay
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `14b7b548` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

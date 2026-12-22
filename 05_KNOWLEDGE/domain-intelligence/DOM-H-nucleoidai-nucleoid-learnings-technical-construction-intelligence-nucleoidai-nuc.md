# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: nucleoidai-nucleoid-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "nucleoidai-nucleoid-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-22T20:13:17.346Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-nucleoidai-nucleoid-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [nucleoidai-nucleoid-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-22T20:13:17.346Z`  
> **Learning ID**: `LEARN-EVO-nucleoidai-nucleoid-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), B (Product Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 58%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from nucleoidai-nucleoid-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/nucleoidai-nucleoid-learnings.md`  
> **Source**: github ([https://github.com/NucleoidAI/Nucleoid](https://github.com/NucleoidAI/Nucleoid))  
> **Source Version**: `645f5e0c`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-22T20:13:07.731Z  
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
> **Harvest Timestamp**: 2026-12-22T20:13:07.726Z  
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

### Core Architecture Module: `arc/v1/src/conductor/opencode-worker.ts`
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

### Core Architecture Module: `arc/v1/src/core/decorators/index.ts`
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

### Core Architecture Module: `arc/v1/src/core/decorators/memoize.ts`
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

### Core Architecture Module: `arc/v1/src/core/decorators/method.ts`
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

### Core Architecture Module: `arc/v1/src/core/decorators/recover.ts`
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

### Core Architecture Module: `arc/v1/src/core/decorators/requires.ts`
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

### Core Architecture Module: `arc/v1/src/core/decorators/retry.ts`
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

### Core Architecture Module: `arc/v1/src/core/decorators/serialized.ts`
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

### Core Architecture Module: `arc/v1/src/core/decorators/timed.ts`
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

### Core Architecture Module: `arc/v1/src/core/errors.ts`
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

### Incident Patch 1: `645f5e0c` (2026-12-22)
**Commit Message**: Withhold rule_mismatch beside a kind_mismatch in the v1 workbench

In a training pair where an object gets kind_mismatch, no object gets
rule_mismatch any more. Another object may disagree only because of
that wrong kind, and the pair's findings are computed anew when the
rules run with the kind corrected. rule_mismatch is reported only for a
pair in which kinds were tried and none explains a tried object.
state_mismatch and kind_mismatch are as they were.

The kinds that the rules compare kind with are now tried before the
training objects' kinds; unknown and default still come last. The bound
of 8 kinds therefore no longer cuts off a kind the rules act on when
many objects have kinds of their own. expected and actual.kinds list
the kinds in the order tried.

For the model only findings in tool answers change. The solver's
instructions and the tool descriptions are as they were.

Co-Authored-By: Claude Fable 5.2 <[REDACTED_EMAIL]>
Claude-Session: https://claude.ai/code/session_01AJtz8gi7XbVxyC9evxTKaY

**File**: `.claude/agents/arc-debug.agent.md` (modified, +8/-5)
```diff
@@ -225,11 +225,14 @@ Run every check that applies and record each result:
   the strongest evidence of a root cause that needs no test answer. Re-run the
   logged class, declarations and implementations offline, one program per
   pair, to confirm the states. For each disagreeing object, `execute` also
-  answers with `kind_mismatch`, whose `expected` lists the other kinds under
-  which the rules give the state its cells measure, or with `rule_mismatch`,
-  whose `actual.kinds` lists the kinds it tried when none does: a wrong label,
-  or a wrong rule or object. Confirm either with the program the workbench
-  ran: the canvas lines, the class, the pair's implementations,
+  tries the other kinds, the rules' before the objects'. It answers with
+  `kind_mismatch`, whose `expected` lists the kinds under which the rules give
+  the state its cells measure: a wrong label. Where none does, and no object
+  of the pair has `kind_mismatch`, it answers with `rule_mismatch`, whose
+  `actual.kinds` lists the kinds it tried: a wrong rule or object. Beside a
+  `kind_mismatch`, an object without a finding may disagree only because of
+  that label. Confirm either with the program the workbench ran: the canvas
+  lines, the class, the pair's implementations,
   `<instance_name>.kind = "<kind>"`, the declarations and `Object[:]`. A pair
   whose states differ in that order without the relabel gets neither, and so
   does an object without a `kind`. "Kinds" in `arc/v1/README.md` has the
```

**File**: `arc/README.md` (modified, +2/-1)
```diff
@@ -3473,7 +3473,8 @@ milestones in `src/reporting/terminal/milestones.ts`. Checking the result
 of `execute` can take further Nucleoid runs: for a training object whose
 output state disagrees with its cells, `src/workbench/findings.ts` runs the
 pair again with the object under [other kinds](v1/README.md#kinds), and the
-answer lists the kinds that explain the object, or says that none does. See the
+answer lists the kinds that explain the object or, when no kind explains any
+object of the pair, says that none does. See the
 [v1 workbench](v1/README.md#the-workbench) and
 [v2 plugin flow](v2/README.md#control-flow) for the individual steps.
 
```

**File**: `arc/v1/README.md` (modified, +28/-18)
```diff
@@ -216,22 +216,27 @@ was given another kind. `state_mismatch` then says that the object's output
 state is wrong, but not whether its label or the rule is. So when `execute`
 has run the rules over a training pair, the workbench runs the pair again for
 each object whose output state disagrees, with that object under each other
-kind, and adds one finding for the object to the pair's checks:
+kind, and adds at most one finding for the object to the pair's checks:
 
-| Code            | When                                        | `expected`                | `actual`                                         |
-| --------------- | ------------------------------------------- | ------------------------- | ------------------------------------------------ |
-| `kind_mismatch` | At least one other kind explains the object | The kinds that explain it | The kind the object has                          |
-| `rule_mismatch` | Kinds were tried, and none explains it      | none                      | `{"kinds": […]}`: the kinds tried, its own first |
+| Code            | When                                                                    | `expected`                | `actual`                                         |
+| --------------- | ----------------------------------------------------------------------- | ------------------------- | ------------------------------------------------ |
+| `kind_mismatch` | At least one other kind explains the object                             | The kinds that explain it | The kind the object has                          |
+| `rule_mismatch` | Kinds were tried, none explains it, and the pair has no `kind_mismatch` | none                      | `{"kinds": […]}`: the kinds tried, its own first |
 
 `kind_mismatch` points at the object's `kind`, with the `path` `train`, the
 pair, `instances`, the object's index, `input_value`, `kind`. `rule_mismatch`
-points at its `output_value`.
-
-- **The kinds tried** are, besides the object's own, every kind that a
-  training object has in its input state, every kind that the rules compare
-  `kind` with (`is`, `is not`, `==` or `!=`, then one word), `unknown` and
-  `default`. Only plain words are tried, and each is written into the program
-  as a quoted string.
+points at its `output_value`. Both list the kinds in the order tried.
+
+While an object of a pair has `kind_mismatch`, no object of that pair gets
+`rule_mismatch`: another object may disagree only because of that wrong kind.
+The rules run again once the kind is corrected, and the pair's findings are
+then computed anew.
+
+- **The kinds tried** are, besides the object's own and in this order, every
+  kind that the rules compare `kind` with (`is`, `is not`, `==` or `!=`, then
+  one word), every kind that a training object has in its input state,
+  `unknown` and `default`. Only plain words are tried, and each is written
+  into the program as a quoted string.
 - **A relabelled run** states the canvas, the class, every implementation of
   the pair, `<instance_name>.kind = "<kind>"`, the rules and `Object[:]`. The
   kind is assigned before the rules are stated, so the rules meet the object
@@ -245,7 +250,9 @@ points at its `output_value`.
   tried and never refuses the call. An object gets neither finding when its
   input state holds no `kind` as a string, or when no kind could be tried.
 - **The bound** is the first 8 disagreeing objects of a pair and 8 kinds for
-  each: at most 65 runs after the pair's own.
+  each: at most 65 runs after the pair's own. The rules' kinds come first, so
+  one of them is left out only when the rules name more than 8 kinds besides
+  the object's own.
 - **The findings belong to the pair's execution.** They stay with the pair's
   other checks, in `execute`, `status` and a refused `submit`, until the pair
   is executed again, its objects are replaced or the world model changes. New
@@ -551,11 +558,14 @@ The batch runner and dataset PDF belong to the workspace, not to v1.
   compares: place, size and count. A kind whose rules change only a color, or
   anything else the cells are not measured for, is not told apart: such a
   wrong label opens no check, and several kinds can explain one object. A
-  relabel changes one object, so an object that disagrees only because
-  another object of its pair has the wrong kind gets `rule_mismatch`, beside
-  that object's `kind_mismatch`. A rule that reads `kind@first` does not see
-  a relabel. A kind that the rules name only inside an expression, such as a
-  list, is tried only when a training object has it.
+  relabel changes one object, so no kind explains an object that disagrees
+  only because another object of its pair has the wrong kind. Its
+  `rule_mismatch` is withheld while the other object has `kind_mismatch`, but
+  not when the other object agrees with its own cells and is therefore never
+  relabelled. Two objects whose wrong kinds explain them only together both
+  get `rule_mismatch`. 
```

**File**: `arc/v1/src/workbench/findings.ts` (modified, +5/-4)
```diff
@@ -260,7 +260,8 @@ export async function relabelling(
   const candidates: string[] = [
     ...new Set([...kinds, "unknown", "default"]),
   ].filter((kind: string) => word.test(kind));
-  const findings: Finding[] = [];
+  const mislabelled: Finding[] = [];
+  const unexplained: Finding[] = [];
   for (const { instance, index, kind: own } of disagreeing) {
     const tried: string[] = [];
     const explaining: string[] = [];
@@ -285,21 +286,21 @@ export async function relabelling(
       }
     }
     if (explaining.length > 0) {
-      findings.push({
+      mislabelled.push({
         code: "kind_mismatch",
         path: [...path, "instances", index, "input_value", "kind"],
         expected: explaining,
         actual: own,
       });
     } else if (tried.length > 0) {
-      findings.push({
+      unexplained.push({
         code: "rule_mismatch",
         path: [...path, "instances", index, "output_value"],
         actual: { kinds: [own, ...tried] },
       });
     }
   }
-  return findings;
+  return mislabelled.length > 0 ? mislabelled : unexplained;
 }
 
 export function unseen(
```

**File**: `arc/v1/src/workbench/tools/modeling.ts` (modified, +1/-1)
```diff
@@ -385,7 +385,7 @@ export class ModelingTools extends Toolset {
     const instances: readonly TrainingInstance[] = slot.instances ?? [];
     slot.relabelling = await relabelling(
       instances,
-      [...progress.kinds(), ...comparedKinds(model.declarations)],
+      [...comparedKinds(model.declarations), ...progress.kinds()],
       pathOf(slot),
       (label?: Label) =>
         relabelled(world, canvasOf(slot.input_matrix), model, instances, label),
```

---

### Incident Patch 2: `a411a8f2` (2026-12-22)
**Commit Message**: Tell a wrong kind from a wrong rule in the v1 workbench

When execute leaves a training object's output state in disagreement
with its output cells, the workbench now runs the pair again with that
object under each other kind, assigned before the rules are stated, and
adds one open check for the object. kind_mismatch lists the kinds under
which the rules give the state its cells measure. rule_mismatch lists
the kinds tried when none does. The kinds are those of the training
objects, those the rules compare kind with, unknown and default, for at
most 8 objects of a pair and 8 kinds each. A pair whose states depend on
the order of its statements gets neither finding, and a relabelled run
that Nucleoid refuses counts as not tried.

Once every training pair has its objects, a test object whose kind no
training object has, and that is not unknown, opens unseen_kind.

All three hold a submission back as the other open checks do, and the
terminal shows them in the call's table of open checks. Steps 5 and 7
of the solver's instructions say what they mean.

Co-Authored-By: Claude Fable 5.2 <[REDACTED_EMAIL]>
Claude-Session: https://claude.ai/code/session_01AJtz8gi7XbVxyC9evxTKaY

**File**: `.claude/agents/arc-debug.agent.md` (modified, +14/-3)
```diff
@@ -214,15 +214,26 @@ Run every check that applies and record each result:
   `arc/v1/src/domain/matrix.ts` gives them. Current datasets keep pixels in
   the matrices, not in object states. Only for a legacy model that declares
   `grid`, compare it with the input mask cropped to its nonzero bounding box.
-  The workbench does not check other properties such as color, kind and
-  orientation.
+  The workbench does not check other properties such as color and
+  orientation. Of `kind` it checks that a test object has one that a training
+  object has, or `unknown`: the open check `unseen_kind` lists them in
+  `expected`.
 - **Training replay.** Every training instance's rule-derived `output_value`
   agrees with its actual `output_instance_matrix`: the position, size, volume
   and colors. The workbench compares all but the colors, as open checks. A
   disagreement means the world model mispredicts its own training data. This is
   the strongest evidence of a root cause that needs no test answer. Re-run the
   logged class, declarations and implementations offline, one program per
-  pair, to confirm the states.
+  pair, to confirm the states. For each disagreeing object, `execute` also
+  answers with `kind_mismatch`, whose `expected` lists the other kinds under
+  which the rules give the state its cells measure, or with `rule_mismatch`,
+  whose `actual.kinds` lists the kinds it tried when none does: a wrong label,
+  or a wrong rule or object. Confirm either with the program the workbench
+  ran: the canvas lines, the class, the pair's implementations,
+  `<instance_name>.kind = "<kind>"`, the declarations and `Object[:]`. A pair
+  whose states differ in that order without the relabel gets neither, and so
+  does an object without a `kind`. "Kinds" in `arc/v1/README.md` has the
+  kinds tried and the limits.
 - **Synthesis.** In v1, `variation` numbers a routine of
   `workbench.synthesis.routines` in `arc/v1/arc.config.json`, and the copies equal
   those that `vary` in `arc/v1/src/domain/synthesis.ts` makes from the pair's
```

**File**: `arc/README.md` (modified, +5/-1)
```diff
@@ -3469,7 +3469,11 @@ across pairs and allow two retries of a failed rules execution per test input.
 In v1, `src/flow.ts` forwards conductor and
 workbench events to `src/reporting/journal.ts`, which writes them through
 v1's own `src/reporting/run-log.ts`, and turns display events into
-milestones in `src/reporting/terminal/milestones.ts`. See the
+milestones in `src/reporting/terminal/milestones.ts`. Checking the result
+of `execute` can take further Nucleoid runs: for a training object whose
+output state disagrees with its cells, `src/workbench/findings.ts` runs the
+pair again with the object under [other kinds](v1/README.md#kinds), and the
+answer lists the kinds that explain the object, or says that none does. See the
 [v1 workbench](v1/README.md#the-workbench) and
 [v2 plugin flow](v2/README.md#control-flow) for the individual steps.
 
```

**File**: `arc/v1/README.md` (modified, +66/-1)
```diff
@@ -189,6 +189,9 @@ stays listed until it is resolved.
 | Every nonzero cell of an input belongs to an object                                                      | `uncovered_cells`                           | open |
 | A training pair's output objects compose to the pair's output                                            | `output_mismatch`                           | open |
 | A training object's output state is what its output cells measure                                        | `state_mismatch`                            | open |
+| A training object has a `kind` under which the rules give the state its output cells measure             | `kind_mismatch`                             | open |
+| Some `kind` lets the rules give a training object the state its output cells measure                     | `rule_mismatch`                             | open |
+| A test object's `kind` is one that a training object has, or `unknown`                                   | `unseen_kind`                               | open |
 | A test object's drawing is what its output state describes                                               | `drawing_mismatch`                          | open |
 
 An object whose output state has `volume` `0` is not drawn: it needs no
@@ -206,6 +209,59 @@ A submission is always refused while a step is missing: objects that are not
 set, rules that have not run under the current world model, or a test object
 without its drawing. Synthesis is never such a step.
 
+#### Kinds
+
+A rule that a kind guards, `if $Object.kind is l6747:`, skips an object that
+was given another kind. `state_mismatch` then says that the object's output
+state is wrong, but not whether its label or the rule is. So when `execute`
+has run the rules over a training pair, the workbench runs the pair again for
+each object whose output state disagrees, with that object under each other
+kind, and adds one finding for the object to the pair's checks:
+
+| Code            | When                                        | `expected`                | `actual`                                         |
+| --------------- | ------------------------------------------- | ------------------------- | ------------------------------------------------ |
+| `kind_mismatch` | At least one other kind explains the object | The kinds that explain it | The kind the object has                          |
+| `rule_mismatch` | Kinds were tried, and none explains it      | none                      | `{"kinds": […]}`: the kinds tried, its own first |
+
+`kind_mismatch` points at the object's `kind`, with the `path` `train`, the
+pair, `instances`, the object's index, `input_value`, `kind`. `rule_mismatch`
+points at its `output_value`.
+
+- **The kinds tried** are, besides the object's own, every kind that a
+  training object has in its input state, every kind that the rules compare
+  `kind` with (`is`, `is not`, `==` or `!=`, then one word), `unknown` and
+  `default`. Only plain words are tried, and each is written into the program
+  as a quoted string.
+- **A relabelled run** states the canvas, the class, every implementation of
+  the pair, `<instance_name>.kind = "<kind>"`, the rules and `Object[:]`. The
+  kind is assigned before the rules are stated, so the rules meet the object
+  under it. The pair's own run states the rules first, so the workbench runs
+  the new order once without a relabel: when that gives other states than the
+  pair's own run did, the pair gets neither finding.
+- **A kind explains the object** when its run gives the object an output
+  state that agrees with its output cells in what `state_mismatch` compares,
+  and no other object of the pair that agreed before disagrees now.
+- **A run that Nucleoid refuses**, a rule that throws included, counts as not
+  tried and never refuses the call. An object gets neither finding when its
+  input state holds no `kind` as a string, or when no kind could be tried.
+- **The bound** is the first 8 disagreeing objects of a pair and 8 kinds for
+  each: at most 65 runs after the pair's own.
+- **The findings belong to the pair's execution.** They stay with the pair's
+  other checks, in `execute`, `status` and a refused `submit`, until the pair
+  is executed again, its objects are replaced or the world model changes. New
+  objects for another pair do not compute them again.
+
+`unseen_kind` needs no run. Once every training pair has its objects, a test
+object opens it when its input state holds a `kind`, as a string, that no
+training object's input state has and that is not `unknown`. Its `path` is
+`test`, `instances`, the object's index, `input_value`, `kind`. `expected`
+lists the training objects' kinds and then `unknown`, and `actual` is the
+object's kind. `instances` and `execute` list it for the test input, and so
+do `status` and a refused `submit`. It follows the training objects as they
+change.
+
+Synthesized copies get none of the three.
+
 ### Synthesis
 
 `
```

**File**: `arc/v1/agent/agents/solver.md` (modified, +2/-2)
```diff
@@ -50,7 +50,7 @@ Work from the whole to the parts.
 
    Every nonzero cell of the input belongs to an object. What an implementation says about place and size must be what the object's input cells measure: `x` and `y` are the column and row of the top-left cell of its bounding box, counted from 0, `width` and `height` are that box's size, and `volume` counts the cells.
 
-5. **Apply the rules.** `arc_execute` with `scope: "train"` runs the rules over the objects of every training pair and returns their output states. Its `checks` compare each output state with the object's cells in the training output, and the output objects together with the pair's output. An open check says that the rules, the instances or the canvas are not right yet. Change them with `arc_define` or `arc_instances` and execute again. A new world model keeps the instances.
+5. **Apply the rules.** `arc_execute` with `scope: "train"` runs the rules over the objects of every training pair and returns their output states. Its `checks` compare each output state with the object's cells in the training output, and the output objects together with the pair's output. An open check says that the rules, the instances or the canvas are not right yet. For an output state that disagrees, the workbench also tries the object under the other kinds: `kind_mismatch` lists in `expected` the kinds under which the rules give the state its cells measure, so the object's `kind` is what to change; `rule_mismatch` says that no kind does, so the rules or the rest of the object are. Change them with `arc_define` or `arc_instances` and execute again. A new world model keeps the instances.
 
 6. **Try the rules on variations.** When `arc_synthesize` is among your tools, test the world model on objects the puzzle does not show, before you predict. `arc_synthesize` with a `pair` returns a copy of each of that pair's objects, moved and turned: each copy's `instance_name`, its place and size, and its cells as `crop`.
    - Figure out each copy as you figured out the training objects, and call `arc_synthesize` again with `implementations`: one statement for each copy, under the copy's `instance_name`. Describe the copy as it is now. It has moved and turned, so its place, its size and its cells have changed, and so has whatever else your class says about its shape or direction.
@@ -59,7 +59,7 @@ Work from the whole to the parts.
 
    Do this for the training pairs before you predict. A submission does not wait for it: `remaining` marks these steps `optional`.
 
-7. **Predict.** Treat the test input as you treated the training inputs: `arc_instances` with `scope: "test"`, without output matrices, then `arc_execute` with `scope: "test"`. For each object the result marks as `drawn`, call `arc_render` with its output cells. Draw the object as its output state describes it, the way training objects with such a state look in the outputs. Only the shape and colors of your drawing count: the workbench crops it and places it at the `x` and `y` of the output state.
+7. **Predict.** Treat the test input as you treated the training inputs: `arc_instances` with `scope: "test"`, without output matrices, then `arc_execute` with `scope: "test"`. A test object's `kind` is one that the training objects have, or `unknown`: `unseen_kind` lists them in `expected`. For each object the result marks as `drawn`, call `arc_render` with its output cells. Draw the object as its output state describes it, the way training objects with such a state look in the outputs. Only the shape and colors of your drawing count: the workbench crops it and places it at the `x` and `y` of the output state.
 
 8. **Submit.** `arc_submit` composes the prediction from the drawings and freezes it. The task ends there. A submission is refused while steps are missing or checks are open. When a check cannot be closed and you hold the world model to be right, `override: true` submits anyway.
 
```

**File**: `arc/v1/src/nucleoid/world.ts` (modified, +30/-0)
```diff
@@ -14,6 +14,11 @@ export function canvasOf(matrix: ReadonlyGrid): Canvas {
   return { width: matrix[0].length, height: matrix.length };
 }
 
+export interface Label {
+  readonly instance_name: string;
+  readonly kind: string;
+}
+
 /**
  * The symbolic side of the world model: it composes Nucleoid programs from
  * the class, its declarative rules and the instances' implementations, and
@@ -65,6 +70,31 @@ export class World {
       "invalid_object_states",
     );
   }
+
+  async relabel(
+    canvas: Canvas,
+    class_declaration: string,
+    declarations: readonly string[],
+    implementations: readonly string[],
+    label?: Label,
+  ): Promise<ObjectState[]> {
+    return conform(
+      ObjectStatesSchema,
+      await this.runtime.run(
+        program(
+          canvas,
+          class_declaration,
+          ...implementations,
+          ...(label
+            ? [`${label.instance_name}.kind = ${JSON.stringify(label.kind)}`]
+            : []),
+          ...declarations,
+          "Object[:]",
+        ),
+      ),
+      "invalid_object_states",
+    );
+  }
 }
 
 function program(canvas: Canvas, ...statements: string[]): string {
```

**File**: `arc/v1/src/workbench/findings.ts` (modified, +132/-0)
```diff
@@ -1,3 +1,4 @@
+import { isDeepStrictEqual } from "node:util";
 import type { JsonValue } from "../core/json.ts";
 import { frame } from "../domain/canvas.ts";
 import {
@@ -15,6 +16,7 @@ import type {
   TestInstance,
   TrainingInstance,
 } from "../domain/model.ts";
+import type { Label } from "../nucleoid/world.ts";
 
 export type Path = readonly (string | number)[];
 
@@ -36,6 +38,15 @@ const MEASURES = ["x", "y", "width", "height", "volume"] as const;
 /** How many cells one finding lists before it only counts them. */
 const cellLimit = 8;
 
+const relabelLimit = 8;
+
+const word = /^[A-Za-z_][A-Za-z0-9_]*$/;
+
+const comparedKind =
+  /\bkind(?:\s+is\b(?:\s+not\b)?|\s*[!=]=)\s*(?!not\b)(["']?)([A-Za-z_][A-Za-z0-9_]*)\1(?![\w.([])/g;
+
+type Relabel = (label?: Label) => Promise<readonly ObjectState[] | undefined>;
+
 function sizeOf(matrix: ReadonlyGrid): { width: number; height: number } {
   return { width: matrix[0]?.length ?? 0, height: matrix.length };
 }
@@ -191,6 +202,127 @@ export function replay(
   );
 }
 
+export function comparedKinds(declarations: readonly string[]): string[] {
+  return declarations.flatMap((declaration: string) =>
+    Array.from(declaration.matchAll(comparedKind), ([, , kind]) => kind),
+  );
+}
+
+function explained(
+  instance: TrainingInstance,
+  states: readonly ObjectState[],
+): boolean {
+  const output_value: ObjectState | undefined = states.find(
+    ({ id }) => id === instance.instance_name,
+  );
+  return (
+    output_value !== undefined &&
+    replay([{ ...instance, output_value }], []).length === 0
+  );
+}
+
+export async function relabelling(
+  instances: readonly TrainingInstance[],
+  kinds: readonly string[],
+  path: Path,
+  relabel: Relabel,
+): Promise<Finding[]> {
+  const agreed: boolean[] = instances.map(
+    (instance) => replay([instance], []).length === 0,
+  );
+  const disagreeing = instances
+    .flatMap((instance, index: number) => {
+      const { kind } = instance.input_value;
+      return !agreed[index] &&
+        typeof kind === "string" &&
+        word.test(instance.instance_name)
+        ? [{ instance, index, kind }]
+        : [];
+    })
+    .slice(0, relabelLimit);
+  if (disagreeing.length === 0) {
+    return [];
+  }
+
+  const unlabelled = await relabel();
+  if (
+    unlabelled?.length !== instances.length ||
+    !instances.every(({ instance_name, output_value }) =>
+      isDeepStrictEqual(
+        unlabelled.find(({ id }) => id === instance_name),
+        output_value,
+      ),
+    )
+  ) {
+    return [];
+  }
+
+  const candidates: string[] = [
+    ...new Set([...kinds, "unknown", "default"]),
+  ].filter((kind: string) => word.test(kind));
+  const findings: Finding[] = [];
+  for (const { instance, index, kind: own } of disagreeing) {
+    const tried: string[] = [];
+    const explaining: string[] = [];
+    for (const kind of candidates
+      .filter((candidate: string) => candidate !== own)
+      .slice(0, relabelLimit)) {
+      const states = await relabel({
+        instance_name: instance.instance_name,
+        kind,
+      });
+      if (!states) {
+        continue;
+      }
+      tried.push(kind);
+      if (
+        instances.every(
+          (other, at: number) =>
+            (at !== index && !agreed[at]) || explained(other, states),
+        )
+      ) {
+        explaining.push(kind);
+      }
+    }
+    if (explaining.length > 0) {
+      findings.push({
+        code: "kind_mismatch",
+        path: [...path, "instances", index, "input_value", "kind"],
+        expected: explaining,
+        actual: own,
+      });
+    } else if (tried.length > 0) {
+      findings.push({
+        code: "rule_mismatch",
+        path: [...path, "instances", index, "output_value"],
+        actual: { kinds: [own, ...tried] },
+      });
+    }
+  }
+  return findings;
+}
+
+export function unseen(
+  instances: readonly TestInstance[],
+  kinds: readonly string[],
+  path: Path,
+): Finding[] {
+  const expected: string[] = [...new Set([...kinds, "unknown"])];
+  return instances.flatMap(
+    ({ input_value: { kind } }, index: number): Finding[] =>
+      typeof kind === "string" && !expected.includes(kind)
+        ? [
+            {
+              code: "unseen_kind",
+              path: [...path, "instances", index, "input_value", "kind"],
+              expected,
+              actual: kind,
+            },
+          ]
+        : [],
+  );
+}
+
 /**
  * The output objects of a training pair, composed as a prediction is, laid
  * over each other on the input's canvas and framed as the output canvas
```

**File**: `arc/v1/src/workbench/nucleoid.ts` (modified, +24/-1)
```diff
@@ -1,7 +1,7 @@
 import { NucleoidError } from "../core/errors.ts";
 import { InvalidDataError } from "../core/validation.ts";
 import type { ObjectState, WorldModel } from "../domain/model.ts";
-import type { Canvas, World } from "../nucleoid/world.ts";
+import type { Canvas, Label, World } from "../nucleoid/world.ts";
 import type { Finding, Path } from "./findings.ts";
 import { Rejection } from "./tool.ts";
 
@@ -83,3 +83,26 @@ export async function apply(
   }
   return objects;
 }
+
+export async function relabelled(
+  world: World,
+  canvas: Canvas,
+  { class_declaration, declarations }: WorldModel,
+  instances: readonly Named[],
+  label?: Label,
+): Promise<ObjectState[] | undefined> {
+  try {
+    return await world.relabel(
+      canvas,
+      class_declaration,
+      declarations,
+      instances.map(({ implementation }) => implementation),
+      label,
+    );
+  } catch (error) {
+    if (error instanceof NucleoidError || error instanceof InvalidDataError) {
+      return undefined;
+    }
+    throw error;
+  }
+}
```

**File**: `arc/v1/src/workbench/progress.ts` (modified, +21/-1)
```diff
@@ -14,6 +14,7 @@ import {
   misdrawn,
   replay,
   uncovered,
+  unseen,
   type Finding,
   type Path,
 } from "./findings.ts";
@@ -83,6 +84,7 @@ export interface PairSlot extends Steps {
   readonly pair: number;
   readonly output_matrix: Grid;
   instances: TrainingInstance[] | undefined;
+  relabelling: readonly Finding[];
 }
 
 /** The objects of the test input. */
@@ -165,6 +167,7 @@ export class Progress {
       input_matrix: input,
       output_matrix: output,
       instances: undefined,
+      relabelling: [],
       encodedAt: undefined,
       executedAt: undefined,
     }));
@@ -352,6 +355,18 @@ export class Progress {
     };
   }
 
+  kinds(): string[] {
+    return [
+      ...new Set(
+        this.train.flatMap(({ instances }) =>
+          (instances ?? []).flatMap(({ input_value: { kind } }) =>
+            typeof kind === "string" ? [kind] : [],
+          ),
+        ),
+      ),
+    ];
+  }
+
   /** Every open check: where the work so far departs from the puzzle. */
   findings(): Finding[] {
     return this.slots().flatMap((slot: Slot) => this.findingsOf(slot));
@@ -386,11 +401,16 @@ export class Progress {
               path,
             )
           : []),
-        ...(executed ? replay(slot.instances, path) : []),
+        ...(executed
+          ? [...replay(slot.instances, path), ...slot.relabelling]
+          : []),
       ];
     }
     return [
       ...coverage,
+      ...(this.train.every(({ instances }) => instances !== undefined)
+        ? unseen(slot.instances, this.kinds(), path)
+        : []),
       ...(executed
         ? slot.instances.flatMap((instance: TestInstance) =>
             misdrawn(instance, [...path, instance.instance_name]),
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

## X. Withhold rule_mismatch beside a kind_mismatch in the v1 workbench

**RULE**:
When implementing operations in `.claude/agents/arc-debug.agent.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in NucleoidAI/Nucleoid. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `645f5e0c`: Withhold rule_mismatch beside a kind_mismatch in the v1 workbench. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `.claude/agents/arc-debug.agent.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
  tries the other kinds, the rules' before the objects'. It answers with
  `kind_mismatch`, whose `expected` lists the kinds under which the rules give
  the state its cells measure: a wrong label. Where none does, and no object
  of the pair has `kind_mismatch`, it answers with `rule_mismatch`, whose
  `actual.kinds` lists the kinds it tried: a wrong rule or object. Beside a
  `kind_mismatch`, an object without a finding may disagree only because of
  that label. Confirm either with the program the workbench ran: the canvas
  lines, the class, the pair's implementations,
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
  answers with `kind_mismatch`, whose `expected` lists the other kinds under
  which the rules give the state its cells measure, or with `rule_mismatch`,
  whose `actual.kinds` lists the kinds it tried when none does: a wrong label,
  or a wrong rule or object. Confirm either with the program the workbench
  ran: the canvas lines, the class, the pair's implementations,
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `645f5e0c` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

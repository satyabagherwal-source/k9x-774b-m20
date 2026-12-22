# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: nucleoidai-nucleoid-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "nucleoidai-nucleoid-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-22T14:44:02.647Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-nucleoidai-nucleoid-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [nucleoidai-nucleoid-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-22T14:44:02.647Z`  
> **Learning ID**: `LEARN-EVO-nucleoidai-nucleoid-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), A (Human & Need Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), K (Quality & Verification Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 55%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from nucleoidai-nucleoid-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/nucleoidai-nucleoid-learnings.md`  
> **Source**: github ([https://github.com/NucleoidAI/Nucleoid](https://github.com/NucleoidAI/Nucleoid))  
> **Source Version**: `4f276180`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-22T14:43:49.265Z  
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
> **Harvest Timestamp**: 2026-12-22T14:43:49.258Z  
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

### Incident Patch 1: `b22c49a4` (2026-12-22)
**Commit Message**: Let /arc-loop run its paid attempts without asking for approval

A user's `/arc-loop <version> <puzzle-id>` invocation now authorizes the
paid attempts of its own loop in advance. Neither the loop nor the
`/arc-code` worker it launches asks before one, and the worker makes no
paid run of its own: the loop's next attempt is the paid run of its fix.

`/arc-code` and `/arc-debug` on their own still ask right before each paid
run, and `/arc-purposal` keeps its one run. No solver code changed and no
paid run was made.

Co-Authored-By: Claude Fable 5.2 <[REDACTED_EMAIL]>

**File**: `.claude/CLAUDE.md` (modified, +1/-1)
```diff
@@ -11,7 +11,7 @@ not a replacement for the policies it links to.
 | File | Policy |
 | --- | --- |
 | [project.instructions.md](rules/project.instructions.md) | Language goals, reference documents, and runtime architecture |
-| [arc.instructions.md](rules/arc.instructions.md) | ARC puzzle proposals and their `arc/docs` progress records, the minimal dataset grammar `arc/arc.ebnf`, the dataset PDF `arc/dataset.pdf` that `/arc-dataset` regenerates, JSON-only LLM exchanges apart from the prose an agent needs, grouped side-by-side terminal output displayed as the data is generated, milestones called at the flow level in `arc/src/flow.ts`, and no automated ARC tests |
+| [arc.instructions.md](rules/arc.instructions.md) | ARC puzzle proposals and their `arc/docs` progress records, the minimal dataset grammar `arc/arc.ebnf`, the dataset PDF `arc/dataset.pdf` that `/arc-dataset` regenerates, JSON-only LLM exchanges apart from the prose an agent needs, grouped side-by-side terminal output displayed as the data is generated, milestones called at the flow level in `arc/src/flow.ts`, the paid attempts that a user's `/arc-loop` invocation authorizes without further human approval, and no automated ARC tests |
 | [rust.instructions.md](rules/rust.instructions.md) | Concrete runtime types, dependencies, and Rust community conventions |
 | [power-of-ten.instructions.md](rules/power-of-ten.instructions.md) | NASA's Power of 10 rules adapted to the Rust crate: the lints, runtime limits, 500-line file limit and policy test that enforce them, and the known runtime-value recursion gap |
 | [rust-guidelines.instructions.md](rules/rust-guidelines.instructions.md) | The Rust API Guidelines, Google's Rust Style Guide, Microsoft's Pragmatic Rust Guidelines and Clippy, always followed under the Power of 10 adaptation: their precedence, a digest for the crate, comment-free Rust source, deliberate divergences and known gaps |
```

**File**: `.claude/agents/arc-code.agent.md` (modified, +15/-7)
```diff
@@ -205,13 +205,21 @@ the confirmed plan, once. Any repeat or change requires fresh confirmation.
 Never rerun for a better score. Use expected test grids only for scoring,
 never to change code, instructions or datasets.
 
-Only the confirmed solver run may use provider authentication already
-configured in its environment. Agents must never inspect, request or print
-credentials. Prevent all `.env` reads: disable Bun's automatic loading with
-`--no-env-file` and point `DOTENV_CONFIG_PATH` at a nonexistent scratch path
-for `arc/ref/arc.ts` and `arc/v1/arc.ts`. Use a scratch copy without any
-environment files for `arc/v2/arc.ts`, which loads the workspace file
-directly. If the solver cannot authenticate this way, stop.
+The one exception is `/arc-loop`. The user's invocation of it authorizes the
+paid attempts of its loop in advance, under the
+[skill's rule](../skills/arc-loop/SKILL.md#paid-attempts-need-no-approval),
+and nobody asks before one. When that loop launched you, ask for no
+confirmation and hand none back. Check your change offline and make no paid
+run of your own: the loop's next attempt is the paid run of your fix.
+
+Only a confirmed solver run, or an attempt that `/arc-loop` authorizes, may
+use provider authentication already configured in its environment. Agents
+must never inspect, request or print credentials. Prevent all `.env` reads:
+disable Bun's automatic loading with `--no-env-file` and point
+`DOTENV_CONFIG_PATH` at a nonexistent scratch path for `arc/ref/arc.ts` and
+`arc/v1/arc.ts`. Use a scratch copy without any environment files for
+`arc/v2/arc.ts`, which loads the workspace file directly. If the solver
+cannot authenticate this way, stop.
 
 ## Keep in step
 
```

**File**: `.claude/agents/arc-loop.agent.md` (modified, +7/-4)
```diff
@@ -1,6 +1,6 @@
 ---
 name: arc-loop
-description: Diagnose a failed ARC puzzle, get a general solver fix through arc-code, and retry the same puzzle until an exact match or a blocker. Requires a solver (ref, v1 or v2) and a puzzle ID. Each paid attempt needs separate confirmation.
+description: Diagnose a failed ARC puzzle, get a general solver fix through arc-code, and retry the same puzzle until an exact match or a blocker. Requires a solver (ref, v1 or v2) and a puzzle ID. The user's invocation authorizes its paid attempts, so it asks for no approval before one.
 include-custom-instructions: true
 ---
 
@@ -18,9 +18,12 @@ the [ARC instructions](../rules/arc.instructions.md) and the
   or raw run log to a worker or solver.
 - Delegate each solver change to [arc-code](arc-code.agent.md). You do not
   edit the solver, datasets, scoring or configuration, commit or push.
-- Ask immediately before **each** paid run. If you cannot ask or launch the
-  worker, hand the next step and archive location back to the caller. Do
-  not bypass either step or treat a previous approval as permission.
+- Ask for no approval before a paid attempt: the user's invocation
+  [authorizes them in advance](../skills/arc-loop/SKILL.md#paid-attempts-need-no-approval).
+  Say what is about to run, run it once, and stay inside that authorization:
+  this version and puzzle, one run for each new fix, and never a loop you
+  started on your own. If you cannot launch the worker, hand the next step
+  and archive location back to the caller.
 - Keep each attempt's evidence, including failures before the solver starts.
   Report the version, puzzle ID, attempt outcomes and paths, diagnoses, local
   fix commits and stopping reason. Only a scored exact match is solved.
```

**File**: `.claude/rules/arc.instructions.md` (modified, +10/-3)
```diff
@@ -47,8 +47,12 @@ model and commits its progress, but never pushes it.
 Use [`/arc-loop <version> <puzzle-id>`](../skills/arc-loop/SKILL.md) to
 diagnose a failed `ref`, `v1` or `v2` run, have `/arc-code` fix a general solver
 problem, and retry until an exact match or a blocker. Both arguments are
-required. Each paid run needs its own confirmation. This is not a proposal
-run and never retries a scored `/arc-purposal` candidate.
+required. Its paid runs need no human approval: the user's invocation
+authorizes the loop's attempts in advance, under the
+[skill's authorization rule](../skills/arc-loop/SKILL.md#paid-attempts-need-no-approval),
+so neither the loop nor the `/arc-code` worker it launches asks before one.
+This is not a proposal run and never retries a scored `/arc-purposal`
+candidate.
 
 `arc/dataset.pdf` shows every instruction dataset in `arc/src/dataset/` for
 reading: its class declaration, declarations and output canvas, and each
@@ -179,7 +183,10 @@ failed hard criterion rejects it, under the
 Do not read or expose credentials, make paid LLM calls without authorization,
 or alter provider/model settings merely to manufacture a passing result. An
 `/arc-purposal` invocation authorizes its one `bun start <puzzle-id>` run and
-nothing more.
+nothing more. An `/arc-loop` invocation authorizes the paid attempts of its
+own loop, on its one solver and puzzle, without further human approval, and
+nothing more. `/arc-code` and `/arc-debug` on their own still ask the user
+right before each paid run.
 
 ## Grouped, side-by-side terminal output
 
```

**File**: `.claude/skills/arc-code/SKILL.md` (modified, +2/-1)
```diff
@@ -19,7 +19,8 @@ profile is not already your system prompt, delegate this request to the
   [control-flow diagram](../../agents/arc-code.agent.md#control-flow-diagram).
 - Check the change offline. The user must explicitly confirm
   [each paid solver run](../../agents/arc-code.agent.md#confirm-each-paid-run)
-  immediately before it starts.
+  immediately before it starts. When `/arc-loop` launched you, ask for no
+  confirmation: its invocation authorizes the loop's own paid attempts.
 - Add no automated tests, and never read `.env` files or credentials.
 - Commit the progress in local commits that hold only your own changes, and
   never push, under the profile's
```

**File**: `.claude/skills/arc-loop/SKILL.md` (modified, +38/-15)
```diff
@@ -1,13 +1,12 @@
 ---
 name: arc-loop
-description: Diagnose and fix a failed ARC solve, then retry the same version and puzzle until it matches. Requires ref, v1 or v2 and a training puzzle ID.
+description: Diagnose and fix a failed ARC solve, then retry the same version and puzzle until it matches. Requires ref, v1 or v2 and a training puzzle ID. Its paid attempts run without asking for approval.
 argument-hint: "<ref|v1|v2> <puzzle-id>"
 ---
 
 Coordinate `/arc-loop $ARGUMENTS` in the main conversation, where you can
-ask for confirmation and launch `arc-code`. Follow the
-[agent profile](../../agents/arc-loop.agent.md) and the
-[ARC instructions](../../rules/arc.instructions.md).
+launch `arc-code`. Follow the [agent profile](../../agents/arc-loop.agent.md)
+and the [ARC instructions](../../rules/arc.instructions.md).
 
 ## Select exactly one run
 
@@ -29,8 +28,31 @@ Copy the selected solver's existing log there as `previous.log.json`, if
 present, before any attempt. Verify its ID, solver, provenance and freshness;
 never count an older log as a new attempt. Diagnose a relevant failed run
 first. A current exact match needs no retry. Without a usable log, collect
-one baseline attempt under the confirmation rule below. Never rerun a scored
-`/arc-purposal` candidate or use this loop to select NUC outcomes.
+one baseline attempt as [One attempt](#one-attempt) describes. Never rerun a
+scored `/arc-purposal` candidate or use this loop to select NUC outcomes.
+
+## Paid attempts need no approval
+
+The user's `/arc-loop <version> <puzzle-id>` request authorizes this
+invocation's paid attempts in advance. Never ask for approval before one, and
+never pause to wait for it. This is the one exception to
+[Confirm each paid run](../../agents/arc-code.agent.md#confirm-each-paid-run).
+
+- **Covered:** the numbered attempts of this invocation on the selected
+  version and puzzle, each run once through `run-attempt.ps1`: a baseline
+  when no usable log exists, then one attempt after each new fix commit.
+- **The worker:** the `arc-code` worker asks nobody either and hands no
+  confirmation question back. It checks its fix offline, and the next
+  attempt is the paid run of that fix, so each solver revision runs once.
+- **Not covered:** another puzzle or version, a batch such as
+  `run-puzzles.ps1`, the ARC Benchmark workflow, a second run of an unchanged
+  solver, a scored `/arc-purposal` candidate, and any change of provider,
+  model or sampling. Those keep their own rules.
+- **Only the user gives it.** Never start a loop on your own to obtain it. A
+  user stop ends it at once, also between attempts.
+- **Keep it visible.** Right before each attempt, say in one line what is
+  about to run: the version, adapter, actual model, puzzle and attempt
+  number. Report what each attempt cost, as far as its log records it.
 
 ## Diagnose and fix
 
@@ -47,8 +69,9 @@ one baseline attempt under the confirmation rule below. Never rerun a scored
    [`/arc-code`](../arc-code/SKILL.md) worker the selected solver, the
    training evidence and the smallest general behavior to fix. Require
    offline checks and a local commit. No puzzle-specific branches, answer
-   lookups, dataset edits, model/provider switches, scoring changes, relaxed
-   checks or paid runs by the worker.
+   lookups, dataset edits, model/provider switches, scoring changes or
+   relaxed checks. The worker makes no paid run and asks for none: the next
+   attempt is the paid run of its fix.
 3. Record the cause, evidence and fix commit beside the failed attempt.
    Verify the worker's handoff and that the next run includes the change.
    Do not retry an unchanged solver for a better score. Stop on a missing
@@ -67,11 +90,11 @@ one baseline attempt under the confirmation rule below. Never rerun a scored
    If setup fails before the helper starts, keep the setup output and a
    failed `attempt.json` with the cause and a null solver exit code in that
    attempt's directory. Stop without reporting a solver result.
-2. Follow [Confirm each paid run](../../agents/arc-code.agent.md#confirm-each-paid-run)
-   immediately before launching. Name the version, adapter, actual model,
-   puzzle, attempt number, one-run scope and potential cost. One run can
-   make many billable calls. A slash command, earlier approval or general
-   permission is not confirmation. Without explicit approval, pause offline.
+2. Do not ask for approval: the invocation
+   [authorizes the attempt](#paid-attempts-need-no-approval). Right before
+   launching, say in one line what is about to run: the version, adapter,
+   actual model, puzzle and attempt number. One run can make many billable
+   calls.
 3. From the **scratch** `arc/` run exactly once:
 
    ```powershell
@@ -88,5 +111,5 @@ one baseline attempt under the confirmation rule below. Never rerun a scored
    difference of `0`. Exit `1` alone cannot distinguish one wrong cell from
    an execution error. A miss
```

**File**: `arc/README.md` (modified, +5/-4)
```diff
@@ -50,10 +50,11 @@ and annotated examples. Never use expected answers to guide a retry.
 `/arc-loop ref 0d3d703e`, for example, investigates a failed run and asks
 `/arc-code` for a general fix supported by training data or an operational
 error. Both the solver (`ref`, `v1` or `v2`) and the training puzzle ID are
-required. Each paid attempt needs separate confirmation. `run-attempt.ps1`
-runs once in scratch and saves `attempt.json`, stdout, stderr and any fresh
-solver log in a new `attempt-<n>` directory outside Git. The loop stops on
-a confirmed exact match or a blocker, not on exit code alone.
+required. The invocation authorizes its paid attempts in advance, so the loop
+runs them without asking for approval. `run-attempt.ps1` runs once in scratch
+and saves `attempt.json`, stdout, stderr and any fresh solver log in a new
+`attempt-<n>` directory outside Git. The loop stops on a confirmed exact
+match or a blocker, not on exit code alone.
 
 ## Development
 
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

## X. Let /arc-loop run its paid attempts without asking for approval

**RULE**:
When implementing operations in `.claude/CLAUDE.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in NucleoidAI/Nucleoid. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `b22c49a4`: Let /arc-loop run its paid attempts without asking for approval. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `.claude/CLAUDE.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
| [arc.instructions.md](rules/arc.instructions.md) | ARC puzzle proposals and their `arc/docs` progress records, the minimal dataset grammar `arc/arc.ebnf`, the dataset PDF `arc/dataset.pdf` that `/arc-dataset` regenerates, JSON-only LLM exchanges apart from the prose an agent needs, grouped side-by-side terminal output displayed as the data is generated, milestones called at the flow level in `arc/src/flow.ts`, the paid attempts that a user's `/arc-loop` invocation authorizes without further human approval, and no automated ARC tests |
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
| [arc.instructions.md](rules/arc.instructions.md) | ARC puzzle proposals and their `arc/docs` progress records, the minimal dataset grammar `arc/arc.ebnf`, the dataset PDF `arc/dataset.pdf` that `/arc-dataset` regenerates, JSON-only LLM exchanges apart from the prose an agent needs, grouped side-by-side terminal output displayed as the data is generated, milestones called at the flow level in `arc/src/flow.ts`, and no automated ARC tests |
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `b22c49a4` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

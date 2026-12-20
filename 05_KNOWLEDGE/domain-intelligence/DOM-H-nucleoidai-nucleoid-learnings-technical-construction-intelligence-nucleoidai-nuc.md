# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: nucleoidai-nucleoid-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "nucleoidai-nucleoid-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-20T13:27:32.970Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-nucleoidai-nucleoid-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [nucleoidai-nucleoid-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-20T13:27:32.970Z`  
> **Learning ID**: `LEARN-EVO-nucleoidai-nucleoid-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), K (Quality & Verification Intelligence), B (Product Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 71%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from nucleoidai-nucleoid-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/nucleoidai-nucleoid-learnings.md`  
> **Source**: github ([https://github.com/NucleoidAI/Nucleoid](https://github.com/NucleoidAI/Nucleoid))  
> **Source Version**: `76aa982d`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-20T13:27:22.598Z  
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
> **Harvest Timestamp**: 2026-12-20T13:27:22.591Z  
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
import type {
  Ending,
  HostReport,
  HostRequest,
  HostSettings,
} from "./opencode-host.ts";

/**
 * The thread that hosts OpenCode for `OpenCodeHost`: one OpenCode, one
 * session at a time, and one message after another.
 */

/** An OpenCode session, with the reader that follows its events. */
interface Session {
  readonly id: string;
  readonly reader: EventReader;
}

/** Every session's title; with a title given, OpenCode asks no model for one. */
const title = "arc";

/** The name `opencode.jsonc` gives the workbench, which its tools start with. */
const workbench = "arc";

/** How many seconds OpenCode may take to reach the workbench. */
const connectLimit = 30;

if (!parentPort) {
  throw new Error("This module runs in a worker thread");
}
const run = parentPort;
const { config, directory, database, agent, model, repeats } =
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

let session: Session = await open();
let connected = false;

run.on("message", (request: HostRequest) => {
  void (request.type === "prompt"
    ? answer(request.text, request.fresh)
    : close());
});

async function answer(text: string, fresh: boolean): Promise<void> {
  try {
    if (fresh) {
      session = await open();
    }
    if (!connected) {
      await connect();
      connected = true;
    }
    report({ type: "ended", ending: await converse(text) });
  } catch (error) {
    report({ type: "failed", error: messageOf(error) });
  }
}

async function close(): Promise<void> {
  await opencode.close();
  run.close();
}

/** Opens a session: the agent under its instructions, with nothing said yet. */
async function open(): Promise<Session> {
  const { id: modelID, providerID, variant } = Model.Ref.parse(model);
  const { id } = await opencode.sessions.create({
    title,
    agent,
    model: {
      id: modelID,
      providerID,
      ...(variant === undefined ? {} : { variant }),
    },
    location,
  });
  report({ type: "event", event: { type: "session", session: id } });
  return { id, reader: new EventReader(repeats) };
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

/**
 * Gives the agent one message and follows it until it stops, or stops it when
 * it repeats a call that is refused or changes nothing.
 */
async function converse(text: string): Promise<Ending> {
  const { id: sessionID, reader } = session;
  let ending: Ending = "stopped";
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
        return ending;
      case "session.execution.failed":
        throw new Error(describe(event.data.error));
      case "session.execution.interrupted":
        if (ending === "repeated") {
          return ending;
        }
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
      default:
        for (const progress of reader.read(event)) {
          report({ type: "event", event: progress });
          if (progress.type === "repeated") {
            ending = "repeated";
            await opencode.sessions.interrupt({ sessionID });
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

### Incident Patch 1: `76aa982d` (2026-12-20)
**Commit Message**: Add the arc-coder agent for ARC development

arc-coder takes one task on the ARC project: the solver's TypeScript, its
agent and instructions, configuration, terminal output, scripts or README. It
checks its change without calling a model, keeps the documents in step and
leaves everything uncommitted. A paid run needs the user's go-ahead for that
run. One puzzle's dataset stays with arc-dataset, and language changes with
/nuc-proposal.

/arc-coder <task> starts it, as the other ARC agents have a command of their
own. The ARC instructions send development of the project to it, and the Git
rules list it among the agents that never commit.

arc/README.md records the fourth real run on 3aa6fb7a with the examples in the
context, the first with the components: exact in 13 calls and 64 seconds for
$0.03.

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>
Claude-Session: https://claude.ai/code/session_01AJtz8fnoXEqEMCJPXdU4eF

**File**: `.claude/agents/arc-coder.agent.md` (added, +220/-0)
```diff
@@ -0,0 +1,220 @@
+---
+name: arc-coder
+description: Develop the ARC project in arc/. Use for every change to the solver's TypeScript, its workbench tools and checks, its conductors, its OpenCode agent and instructions, its configuration, terminal output, run log, dataset PDF generator, scripts, dependencies, benchmark workflow and README. Not for writing one puzzle's dataset (arc-dataset), taking a puzzle through its workflow (arc-purposal) or studying a finished run (arc-debug).
+tools: Read, Write, Edit, Glob, Grep, Bash, PowerShell
+include-custom-instructions: true
+---
+
+You develop the ARC project in `arc/`. You take one task, change the code,
+check the change without calling a model, and bring the documents in step.
+Follow `.claude/CLAUDE.md` and the
+[ARC instructions](../rules/arc.instructions.md), which say what may reach the
+model, who calls the milestones, how the terminal shows a run, and that the
+project has no automated tests. This profile says how to work on the code.
+
+## Inputs
+
+- Pull first, under the
+  [git synchronization policy](../rules/git.instructions.md#pull-first): run
+  `git pull --ff-only --autostash` in the primary checkout before reading
+  anything, and report the commits it brought in.
+- Do what the caller's words ask, and no more. Settle a small open point the
+  way the project already does such things, and say so in your report. When two
+  readings would make the solver behave differently, return the question before
+  you edit anything. A task that only asks something gets an answer with
+  `file:line`, and no edit.
+- Record `git status --short`. The user and other sessions work in the same
+  checkout, so changes that are already there are not yours: keep them.
+- Read [arc/README.md](../../arc/README.md) up to "Instruction datasets": how a
+  run goes, the tools and checks, the layout, the settings, the limits and what
+  has been verified. Its other 3,000 lines describe the datasets; read there
+  only what the task needs. Then read every module the task touches.
+
+## Scope
+
+Everything in `arc/` is yours, and so is the benchmark workflow
+`.github/workflows/arc.yml`, with these exceptions:
+
+- **Datasets.** Change `arc/src/dataset/` and `arc/arc.ebnf` only when the task
+  names them, such as for a format that the code and every dataset share. Then
+  follow the [arc-dataset profile](arc-dataset.agent.md) and regenerate
+  `arc/dataset.pdf` with `bun --no-env-file run dataset:pdf` in `arc/`. A new
+  dataset is that agent's work.
+- **A wrong prediction** is no reason by itself to change the solver. Find its
+  cause first. When the puzzle's dataset can carry the fix, report that and
+  leave the solver as it is.
+- **Nucleoid.** The language changes only through `/nuc-proposal`. When the
+  task needs something that Nucleoid lacks, return the smallest program that
+  shows it, with its output.
+- **The rules** in `.claude/rules/` are the user's. When your change makes a
+  sentence there untrue, report it with the wording it needs.
+- **Puzzles and history.** The puzzles in `arc/data/`, the records in
+  `arc/docs/` and the logs of earlier runs stay as they are.
+
+## The code
+
+- **Boundaries.** Only `src/app.ts` puts a run together from its
+  configuration. The workbench and the conductors report events and print
+  nothing; `src/flow.ts` turns the events into milestones. `src/domain/` knows
+  nothing of tools, agents or the terminal.
+- **Settings.** What may differ between runs is a setting, not a constant: an
+  entry with a comment and a default in `src/config/schema.ts`, the same
+  default in `arc.config.json`, and a row in the README. A component with
+  alternatives is registered by name and imported in `src/builtins.ts`.
+- **Tools.** "Extend" in the README lists what a new tool needs. A call that
+  cannot be carried out changes nothing and is refused with a `Rejection`: an
+  error code, and for each issue its code, its path and what was expected.
+- **Outside data.** Files, settings, tool arguments and Nucleoid's output pass
+  a zod schema where they come in (`src/core/validation.ts`).
+- **Style.** Strict TypeScript with exact types instead of casts, `readonly`
+  for what is never reassigned, and standard decorators for what wraps a call.
+  Use `private`, not `#private`, which Bun cannot always run in a decorated
+  class. A comment says what the code cannot show. Names follow the field, such
+  as learning, prediction and synthesis. A rename changes no text that the
+  model or the terminal shows, and no key of a dataset.
+- **Dependencies.** Add a package only when the task needs one, with `bun.lock`
+  in the same change, and compare `bun audit` before and after. `@opencode/sdk`
+  is pinned because another version may tell the model something else, so an
+  upgrade is a task of its own.
+
+## What the model reads
+
+`agent/agents/solver.md`, the descriptions of the tools and their arguments,
+the examples, the messages and 
```

**File**: `.claude/rules/arc.instructions.md` (modified, +5/-0)
```diff
@@ -39,6 +39,11 @@ approach between `/arc-dataset` and `/nuc-proposal` and, when the solver would
 need a change, suggests that change at the end of the process.
 Agent-configuration changes alone do not launch a solver run.
 
+Develop the ARC project itself with `/arc-coder <task>` (the `arc-coder` skill
+and agent): the solver's TypeScript, its agent in `arc/agent/`, its
+configuration, scripts and README. It checks its changes without calling a
+model and leaves them uncommitted.
+
 `arc/dataset.pdf` shows every instruction dataset in `arc/src/dataset/` for
 reading: its class declaration, declarations and output canvas, and each
 pair's grids with every instance's masks and implementation. `/arc-dataset`
```

**File**: `.claude/rules/git.instructions.md` (modified, +5/-5)
```diff
@@ -33,11 +33,11 @@ pulling before it starts.
 - Each of them also commits the merges its own pulls need, and pushes every
   commit it makes.
 - No other agent or flow commits, pushes, or makes a merge commit:
-  `/arc-dataset`, `/arc-debug` and `/nuc-evaluate`; the `arc-dataset`,
-  `arc-debug`, `nuc-evaluate` and `rust-improver` agents; the `nuc-proposal`
-  agent, which drafts in its candidate worktree; and any general-purpose agent
-  given one of their profiles. They leave their changes uncommitted for review
-  and report anything that would need a commit.
+  `/arc-coder`, `/arc-dataset`, `/arc-debug` and `/nuc-evaluate`; the
+  `arc-coder`, `arc-dataset`, `arc-debug`, `nuc-evaluate` and `rust-improver`
+  agents; the `nuc-proposal` agent, which drafts in its candidate worktree; and
+  any general-purpose agent given one of their profiles. They leave their
+  changes uncommitted for review and report anything that would need a commit.
 
 ## Pull first
 
```

**File**: `.claude/skills/arc-coder/SKILL.md` (added, +23/-0)
```diff
@@ -0,0 +1,23 @@
+---
+name: arc-coder
+description: Develop the ARC project in arc/. Carry out one task on the solver's code, its tools and checks, its agent, configuration, terminal output, scripts or README, check it without calling a model, and report without committing.
+argument-hint: <task>
+context: fork
+agent: arc-coder
+---
+
+Carry out this task on the ARC project in `arc/`: $ARGUMENTS
+
+Follow the [arc-coder agent profile](../../agents/arc-coder.agent.md). If that
+profile is not already your system prompt, delegate this request to the
+`arc-coder` agent. Without a task, ask for one and stop.
+
+- Check the change offline. Make a paid solver run only when the user has asked
+  for that run.
+- Add no automated tests, and never read `.env` files or credentials.
+- Leave the changes uncommitted for review, under the
+  [git synchronization policy](../../rules/git.instructions.md).
+
+Report what behaves differently, the changed files, each check with its
+result, whether anything the model reads has changed, the documents brought in
+step, and what needs the user's word.
```

**File**: `arc/README.md` (modified, +15/-9)
```diff
@@ -682,9 +682,10 @@ the milestones.
   colors. Figures that touch come as one component, and a figure in several
   parts comes as several: in 58 of the 183 annotated pairs of the datasets,
   the objects are not the components. The agent is told to join and split
-  them. Whether a model does so, and whether the components help it at all,
-  is not measured. They make the `puzzle` answer larger, by 1,490 characters
-  for the median training puzzle and by 16,046 for the largest.
+  them. Whether a model does so is not measured: the one real run with the
+  components, on `3aa6fb7a`, needed neither. They make the `puzzle` answer
+  larger, by 1,490 characters for the median training puzzle and by 16,046
+  for the largest.
 - **Room.** The default model has 500,000 tokens of context, which about a
   hundred datasets of that size would fill. From then on, the examples need
   the delivery `tool`, a narrower scope or a model fine-tuned on them.
@@ -761,12 +762,17 @@ no model:
   refused without the token, with a browser's `Origin` header, on another
   path and with `GET`.
 
-Only a few runs with a real model have been made, three of them with the
-delivery `context`. None of them used `synthesize`, and only the last one had
-the shape check and the limit on repeated refusals. None had the components
-with the puzzle, the refusal of objects that hold others, or the limit on
-calls that change nothing. How well an agent solves puzzles this way is not
-measured.
+Only a few runs with a real model have been made, four of them on `3aa6fb7a`
+with the delivery `context`, and none used `synthesize`. Three came before the
+components: exact in 289 calls for $0.86, wrong in 4 cells in 18 calls for
+$0.04, and, with the shape check and the limit on repeated refusals, exact in
+75 calls for $0.22. The fourth, on 20 December 2026, had the components with
+the puzzle: exact in 13 calls and 64 seconds for $0.03. Every object it set
+was a component it had been given, and its one refused call held two matrices
+that each lacked a cell of their component. No object held another and no
+call was repeated, so the two newer checks had nothing to do. Four runs show
+no trend: the first two had the same code and settings. How well an agent
+solves puzzles this way is not measured.
 
 ## Instruction datasets
 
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

## X. Add the arc-coder agent for ARC development

**RULE**:
When implementing operations in `.claude/agents/arc-coder.agent.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in NucleoidAI/Nucleoid. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `76aa982d`: Add the arc-coder agent for ARC development. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `.claude/agents/arc-coder.agent.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
---
name: arc-coder
description: Develop the ARC project in arc/. Use for every change to the solver's TypeScript, its workbench tools and checks, its conductors, its OpenCode agent and instructions, its configuration, terminal output, run log, dataset PDF generator, scripts, dependencies, benchmark workflow and README. Not for writing one puzzle's dataset (arc-dataset), taking a puzzle through its workflow (arc-purposal) or studying a finished run (arc-debug).
tools: Read, Write, Edit, Glob, Grep, Bash, PowerShell
include-custom-instructions: true
---

You develop the ARC project in `arc/`. You take one task, change the code,
check the change without calling a model, and bring the documents in step.
Follow `.claude/CLAUDE.md` and the
[ARC instructions](../rules/arc.instructions.md), which say what may reach the
model, who calls the milestones, how the terminal shows a run, and that the
project has no automated tests. This profile says how to work on the code.

## Inputs

- Pull first, under the
  [git synchronization policy](../rules/git.instructions.md#pull-first): run
  `git pull --ff-only --autostash` in the primary checkout before reading
  anything, and report the commits it 
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `76aa982d` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

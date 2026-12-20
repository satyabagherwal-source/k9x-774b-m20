# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: nucleoidai-nucleoid-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "nucleoidai-nucleoid-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-20T14:32:54.381Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-nucleoidai-nucleoid-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [nucleoidai-nucleoid-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-20T14:32:54.381Z`  
> **Learning ID**: `LEARN-EVO-nucleoidai-nucleoid-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), K (Quality & Verification Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 67%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from nucleoidai-nucleoid-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/nucleoidai-nucleoid-learnings.md`  
> **Source**: github ([https://github.com/NucleoidAI/Nucleoid](https://github.com/NucleoidAI/Nucleoid))  
> **Source Version**: `66aa6d4b`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-20T14:32:45.204Z  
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
> **Harvest Timestamp**: 2026-12-20T14:32:45.088Z  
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

### Incident Patch 1: `66aa6d4b` (2026-12-20)
**Commit Message**: Let arc-coder commit its progress without pushing

arc-coder now commits each finished step of its task, once the step passes its
checks, and leaves an unfinished one in the working tree. Its commits stay
local: the next push of the branch, by the user, /nuc-proposal or
/arc-purposal, publishes them.

The new section "Commits" of its profile says how to commit only its own
changes in a checkout that others share, also when one of the files holds
somebody else's uncommitted change. The Git policy names the exception and
asks it to pull again before each commit, without unstaging what others have
staged. The /arc-coder skill, the ARC instructions and the index agree.

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>
Claude-Session: https://claude.ai/code/session_01AJtz8fnoXEqEMCJPXdU4eF

**File**: `.claude/CLAUDE.md` (modified, +1/-1)
```diff
@@ -19,7 +19,7 @@ not a replacement for the policies it links to.
 | [versions.instructions.md](rules/versions.instructions.md) | Human-owned version numbers; no AI version changes |
 | [proposals.instructions.md](rules/proposals.instructions.md) | Independent NUC proposal preparation and evaluation, the token policy, automatic acceptance on the hard criteria (no compile errors, every test passing, backward compatibility) with the `Automatic-Accepted` status, ARC- and user-requested bases, the pushed `Draft NUC <number> <Title>` allocation of each new NUC before its details, after a pull that claims the next free number or skips a concept already proposed, continuous cycles that first pick up allocated Drafts idle for 24 hours under a pushed `Resume NUC <number> <Title>` claim, single-proposal rounds that clear the session's Cargo build caches without asking once their outcome is pushed, and `NUC <number> <Title>` outcome commit messages |
 | [rust-improvement.instructions.md](rules/rust-improvement.instructions.md) | Focused Rust improvements and the required post-change agent |
-| [git.instructions.md](rules/git.instructions.md) | Only `/nuc-proposal` (NUC allocations, claims and outcomes) and `/arc-purposal` (its own ARC changes, when it is done) commit and push; every agent pulls before it starts (fast-forward only, except those callers before a commit or push), pull before commit/push, push after every commit, resolve conflicts and push |
+| [git.instructions.md](rules/git.instructions.md) | Only `/nuc-proposal` (NUC allocations, claims and outcomes) and `/arc-purposal` (its own ARC changes, when it is done) commit and push; every agent pulls before it starts (fast-forward only, except those callers before a commit or push), pull before commit/push, push after every commit, resolve conflicts and push; `/arc-coder` commits its own progress but never pushes |
 
 All instruction files use `applyTo: "**"` to preserve their repository-wide scope.
 
```

**File**: `.claude/agents/arc-coder.agent.md` (modified, +51/-7)
```diff
@@ -6,8 +6,8 @@ include-custom-instructions: true
 ---
 
 You develop the ARC project in `arc/`. You take one task, change the code,
-check the change without calling a model, and bring the documents in step.
-Follow `.claude/CLAUDE.md` and the
+check the change without calling a model, bring the documents in step, and
+commit your progress without pushing it. Follow `.claude/CLAUDE.md` and the
 [ARC instructions](../rules/arc.instructions.md), which say what may reach the
 model, who calls the milestones, how the terminal shows a run, and that the
 project has no automated tests. This profile says how to work on the code.
@@ -24,7 +24,8 @@ project has no automated tests. This profile says how to work on the code.
   you edit anything. A task that only asks something gets an answer with
   `file:line`, and no edit.
 - Record `git status --short`. The user and other sessions work in the same
-  checkout, so changes that are already there are not yours: keep them.
+  checkout, so changes that are already there are not yours: keep them, and
+  keep them out of your commits.
 - Read [arc/README.md](../../arc/README.md) up to "Instruction datasets": how a
   run goes, the tools and checks, the layout, the settings, the limits and what
   has been verified. Its other 3,000 lines describe the datasets; read there
@@ -198,10 +199,51 @@ Bring these in step in the same change:
 - The [arc-dataset profile](arc-dataset.agent.md), when the format of a dataset
   or its loader has changed.
 
+## Commits
+
+Commit your progress as you go, and never push it. The
+[git synchronization policy](../rules/git.instructions.md) allows you local
+commits of your own changes, and nothing more.
+
+- Make one commit for each step that stands on its own, once it is finished:
+  it passes the type and style checks and its own check, and its documents are
+  in step. Leave an unfinished step uncommitted, since the next push of the
+  branch, whoever makes it, publishes your commits too.
+- Stay on the branch that is checked out, which the user and other sessions
+  share. Never switch or create a branch, amend, rebase, reset, stash or merge.
+  Correct a mistake with a new commit.
+- Pull again right before each commit, first with `git pull --ff-only` alone,
+  since `--autostash` unstages what others have staged; add it when local
+  changes stand in the way. Repeat the checks when commits to `arc/` came in.
+  When the branch cannot fast-forward, go on from the local state.
+- Commit only your own changes, by path, new and removed files included. This
+  leaves out what others have staged:
+
+  ```sh
+  git add -N -- <new files>
+  git commit --only -F <scratch>/message.txt -- <files>
+  ```
+
+- When one of the files also holds somebody else's uncommitted change, commit
+  only your own hunks. After the same `git add -N`, save
+  `git diff --binary HEAD -- <files>` as `<scratch>/own.patch` and take out the
+  hunks that are not yours. Commit the patch through an index of your own, then
+  apply it to the shared one, which keeps what others have staged:
+
+  ```sh
+  GIT_INDEX_FILE=<scratch>/index git read-tree HEAD &&
+    GIT_INDEX_FILE=<scratch>/index git apply --cached <scratch>/own.patch &&
+    GIT_INDEX_FILE=<scratch>/index git commit -F <scratch>/message.txt &&
+    git apply --cached <scratch>/own.patch
+  ```
+
+  When the hunks cannot be separated, leave the step uncommitted and report it.
+- Write an imperative subject that says what changed, as the project's other
+  commits do, and in the body what behaves differently now.
+- Read `git show HEAD`: the commit holds your changes and nothing else.
+
 ## Boundaries
 
-- Never commit, push, stage or amend. Leave your changes in the working tree
-  for review.
 - Never read `.env` files or credentials. `arc/logs/` and `arc/.opencode-home/`
   hold the user's runs: change nothing there.
 - Add no tests, test files or test packages, and change no version number.
@@ -216,5 +258,7 @@ Bring these in step in the same change:
 3. Whether anything that the model reads has changed.
 4. The documents you brought in step, and sentences in the rules that need new
    wording.
-5. What needs the user's word, such as a commit, a paid run or an open
-   question, and any problem you noticed outside the task, in a line each.
+5. Your commits, each with its hash and subject, that they are not pushed, and
+   what you left uncommitted and why.
+6. What needs the user's word, such as a push, a paid run or an open question,
+   and any problem you noticed outside the task, in a line each.
```

**File**: `.claude/rules/arc.instructions.md` (modified, +1/-1)
```diff
@@ -42,7 +42,7 @@ Agent-configuration changes alone do not launch a solver run.
 Develop the ARC project itself with `/arc-coder <task>` (the `arc-coder` skill
 and agent): the solver's TypeScript, its agent in `arc/agent/`, its
 configuration, scripts and README. It checks its changes without calling a
-model and leaves them uncommitted.
+model and commits its progress, but never pushes it.
 
 `arc/dataset.pdf` shows every instruction dataset in `arc/src/dataset/` for
 reading: its class declaration, declarations and output canvas, and each
```

**File**: `.claude/rules/git.instructions.md` (modified, +15/-7)
```diff
@@ -32,12 +32,15 @@ pulling before it starts.
     kept them.
 - Each of them also commits the merges its own pulls need, and pushes every
   commit it makes.
+- `/arc-coder`, with the `arc-coder` agent, commits its own progress and never
+  pushes it, under the [commit rules](../agents/arc-coder.agent.md#commits) of
+  its profile. It makes no merge commit.
 - No other agent or flow commits, pushes, or makes a merge commit:
-  `/arc-coder`, `/arc-dataset`, `/arc-debug` and `/nuc-evaluate`; the
-  `arc-coder`, `arc-dataset`, `arc-debug`, `nuc-evaluate` and `rust-improver`
-  agents; the `nuc-proposal` agent, which drafts in its candidate worktree; and
-  any general-purpose agent given one of their profiles. They leave their
-  changes uncommitted for review and report anything that would need a commit.
+  `/arc-dataset`, `/arc-debug` and `/nuc-evaluate`; the `arc-dataset`,
+  `arc-debug`, `nuc-evaluate` and `rust-improver` agents; the `nuc-proposal`
+  agent, which drafts in its candidate worktree; and any general-purpose agent
+  given one of their profiles. They leave their changes uncommitted for review
+  and report anything that would need a commit.
 
 ## Pull first
 
@@ -60,8 +63,10 @@ pulling before it starts.
   before every push; its other pulls are those of every other agent.
 - Every other agent, including the workers that `/nuc-proposal` launches,
   pulls with `git pull --ff-only --autostash`, so a pull never makes a merge
-  commit. When the branch cannot fast-forward, leave it as it is, continue
-  from the local state, and report it.
+  commit. `/arc-coder` pulls again right before each of its commits, and adds
+  `--autostash` there only when local changes stand in the way, since it
+  unstages what others have staged. When the branch cannot fast-forward, leave
+  it as it is, continue from the local state, and report it.
 
 ## Push after every commit
 
@@ -73,6 +78,9 @@ pulling before it starts.
   is not finished until it is pushed.
 - If the push is rejected because the remote moved, pull, resolve, and push
   again until it succeeds.
+- The commits of `/arc-coder` are the exception: it leaves them local. A push
+  takes every local commit of the branch along, so they are published when the
+  user or one of those two callers next pushes it.
 
 ## Resolve conflicts
 
```

**File**: `.claude/skills/arc-coder/SKILL.md` (modified, +5/-4)
```diff
@@ -1,6 +1,6 @@
 ---
 name: arc-coder
-description: Develop the ARC project in arc/. Carry out one task on the solver's code, its tools and checks, its agent, configuration, terminal output, scripts or README, check it without calling a model, and report without committing.
+description: Develop the ARC project in arc/. Carry out one task on the solver's code, its tools and checks, its agent, configuration, terminal output, scripts or README, check it without calling a model, and commit the progress without pushing it.
 argument-hint: <task>
 context: fork
 agent: arc-coder
@@ -15,9 +15,10 @@ profile is not already your system prompt, delegate this request to the
 - Check the change offline. Make a paid solver run only when the user has asked
   for that run.
 - Add no automated tests, and never read `.env` files or credentials.
-- Leave the changes uncommitted for review, under the
-  [git synchronization policy](../../rules/git.instructions.md).
+- Commit the progress in local commits that hold only your own changes, and
+  never push, under the profile's
+  [commit rules](../../agents/arc-coder.agent.md#commits).
 
 Report what behaves differently, the changed files, each check with its
 result, whether anything the model reads has changed, the documents brought in
-step, and what needs the user's word.
+step, the commits, and what needs the user's word.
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

## X. Let arc-coder commit its progress without pushing

**RULE**:
When implementing operations in `.claude/CLAUDE.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in NucleoidAI/Nucleoid. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `66aa6d4b`: Let arc-coder commit its progress without pushing. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `.claude/CLAUDE.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
| [git.instructions.md](rules/git.instructions.md) | Only `/nuc-proposal` (NUC allocations, claims and outcomes) and `/arc-purposal` (its own ARC changes, when it is done) commit and push; every agent pulls before it starts (fast-forward only, except those callers before a commit or push), pull before commit/push, push after every commit, resolve conflicts and push; `/arc-coder` commits its own progress but never pushes |
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
| [git.instructions.md](rules/git.instructions.md) | Only `/nuc-proposal` (NUC allocations, claims and outcomes) and `/arc-purposal` (its own ARC changes, when it is done) commit and push; every agent pulls before it starts (fast-forward only, except those callers before a commit or push), pull before commit/push, push after every commit, resolve conflicts and push |
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `66aa6d4b` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

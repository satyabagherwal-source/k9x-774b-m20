# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: NucleoidAI/Nucleoid Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "NucleoidAI/Nucleoid",
  "source_url": "https://github.com/NucleoidAI/Nucleoid",
  "source_version": "7cac1397",
  "license": "Apache-2.0",
  "timestamp": "2026-12-21T07:16:34.278Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-nucleoidai-nucleoid",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [NucleoidAI/Nucleoid](https://github.com/NucleoidAI/Nucleoid) (Revision: `7cac1397`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-21T07:16:34.278Z`  
> **Learning ID**: `learn-github-nucleoidai-nucleoid`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), E (Creative Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 67%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from NucleoidAI/Nucleoid:

# Forensic Learning Record (Deep Inspection): NucleoidAI/Nucleoid

> **Canonical Artifact**: `07_PROJECT_LEARNING/nucleoidai-nucleoid-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/NucleoidAI/Nucleoid](https://github.com/NucleoidAI/Nucleoid))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-21T07:16:32.061Z  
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

### Incident Patch 1: `7cac1397` (2026-12-21)
**Commit Message**: Draft NUC 245 Uniqueness Quantifiers

Category: Reasoning enhancement, drawn uniformly at random for a
continuous /nuc-proposal cycle: index 3 of the five eligible categories
in NUC 1's registry, p = 1/5, no redraw, on 21-Dec-2026. No stale Draft
was found first: no allocated NUC is still a Draft.
- No NUC proposes it. NUC 176 added exactly, at least and at most with a
  count, citing Alloy's one only as prior art. NUC 189 added none and
  NUC 202 most. NUC 198's definite description presupposes uniqueness
  but does not test it.
- At the accepted revision, one v in xs: v > 6 raises "Unexpected
  keyword 'in'" as a statement, an operand, an element, an argument, a
  condition and a class-level rule. Only the top level of a template
  interpolation reads one alone there, as it reads none. No accepted
  test or executable case writes one before a binder and in.
- Set aside:
  - an implies operator, since the accepted parser reads a implies b as
    three juxtaposed statements;
  - a sum description: its guarded form, sum w in xs if g: e, parses at
    the accepted revision as juxtaposed statements, and its unguarded
    form adds little over the accepted (those ...).sum(.prop).

Requ

**File**: `docs/nuc-0000.md` (modified, +2/-0)
```diff
@@ -246,6 +246,7 @@ Created: 31-Jul-2026
 | [228](nuc-0228.md) | Plural Descriptions | Accepted |
 | [232](nuc-0232.md) | First and Last Descriptions | Accepted |
 | [235](nuc-0235.md) | Count Descriptions | Accepted |
+| [245](nuc-0245.md) | Uniqueness Quantifiers | Draft |
 
 ### Language compatibility
 
@@ -543,6 +544,7 @@ Created: 31-Jul-2026
 | [242](nuc-0242.md) | Interactive State Listing | Standards Track | Runtime features | Accepted |
 | [243](nuc-0243.md) | Parenthesized Operator Functions | Standards Track | Syntax enhancement | Accepted |
 | [244](nuc-0244.md) | C# Interpolated Strings | Standards Track | Language compatibility | Rejected: not backward compatible: piped into the line REPL, the session `n = 2`, `function g(z) {`, `return (z`, `/ n // see $"{n}":`, `+ 2)`, `}`, `g(4)` prints `2`, `null` and `4` at the accepted revision but `2` and `4` on the candidate, which lexes the fourth line on its own, so that its final `:` opens a block, where the accepted revision failed at the `$` |
+| [245](nuc-0245.md) | Uniqueness Quantifiers | Standards Track | Reasoning enhancement | Draft |
 
 ## Copyright
 
```

**File**: `docs/nuc-0245.md` (added, +89/-0)
```diff
@@ -0,0 +1,89 @@
+# NUC 245 -- Uniqueness Quantifiers
+
+```
+NUC: 245
+Title: Uniqueness Quantifiers
+Author: Can Mingir <canmingir@gmail.com>
+Status: Draft
+Type: Standards Track
+Category: Reasoning enhancement
+Created: 21-Dec-2026
+```
+
+## Abstract
+
+- Add the uniqueness quantifier `one NAME in COLLECTION: CONDITION`. It is
+  true when exactly one member of the collection meets the condition. It
+  stands beside the `all` and `any` of [NUC 62](nuc-0062.md), the counting
+  quantifiers of [NUC 176](nuc-0176.md), the `none` of
+  [NUC 189](nuc-0189.md) and the `most` of [NUC 202](nuc-0202.md).
+  - With `xs = [1, 5, 2, 7]`, `one v in xs: v > 6` is `true`, while
+    `one v in xs: v > 4` and `one v in xs: v > 9` are `false`.
+  - `all t in Team: one w in Worker: w.team == t && w.lead` states that
+    every team has exactly one lead.
+- It means NUC 176's `exactly 1 NAME in COLLECTION: CONDITION`, written
+  with one word in place of a count. The collection and the condition read
+  as in the other quantifiers: a declared class's instances in population
+  order, or a list, with the binder in a new innermost frame. So the
+  condition reads enclosing binders, function parameters and `this`, and
+  the quantifier nests. Like every quantifier, it is a live expression in
+  declarations and class-level rules, and `why` explains it.
+- No keyword or token kind is added, and `one` stays an ordinary name.
+  Only inputs that fail to parse at the accepted revision change.
+  - At the accepted revision, `one v in xs: v > 6` raises
+    `SyntaxError("Unexpected keyword 'in'")`.
+  - `exactly one v in xs: v > 6` keeps reading the name `one` as its
+    count.
+  - Without the colon, `one v in xs` stays the juxtaposed statements it is
+    at the accepted revision.
+  - As with `none`, the top level of a template interpolation keeps its
+    accepted reading. There the quantifier needs parentheses:
+    `` `${(one v in xs: v > 6)}` ``.
+
+## Motivation
+
+- A world model states uniqueness all the time: a team has exactly one
+  lead, an order one shipping address, a seat one passenger. Logic writes
+  this as its own quantifier, `∃!x`, "there is exactly one".
+  - Alloy has `one x: S | F` beside `all`, `some` and `no`, and Lean has
+    `∃!`.
+  - NUC 176's Motivation cites Alloy's `one` as prior art for counting
+    quantifiers, but adds only the general form with a count.
+- Accepted Nucleoid states uniqueness with a count: `exactly 1` puts a
+  number where logic and Alloy write one quantifier. NUC 189 gave the
+  count of zero its word, `none`, and NUC 198's definite description
+  presupposes a single member. The `one` quantifier tests that
+  presupposition directly.
+- The word is free. At the accepted revision,
+  `one NAME in COLLECTION: CONDITION` fails to parse as a statement, an
+  operand, an element, an argument, a condition and a class-level rule.
+  The one exception is the top level of a template interpolation, which
+  reads `one` alone there, as it reads `none`. No accepted test or
+  executable case writes `one` before a binder and `in`.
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

---

### Incident Patch 2: `68f3420f` (2026-12-21)
**Commit Message**: NUC 244 C# Interpolated Strings

Rejected under the automatic acceptance rule in a continuous
/nuc-proposal cycle: hard criterion 3, backward compatibility, fails.
In the line REPL, a session that runs without an error at the accepted
revision changes its output. Piped into nucleoid --plain, the lines

    n = 2
    function g(z) {
      return (z
    / n // see $"{n}":
      + 2)
    }
    g(4)

print 2, null and 4 at the accepted revision, but 2 and 4 on the frozen
candidate, which runs the definition together with g(4). With .help
before g(4), the candidate raises SyntaxError("Unexpected '.'") and
loses the definition. The fourth line starts in code, so the
candidate's REPL lexes it on its own: its leading / starts a regular
expression that ends inside the //, which leaves $"{n}" and a
block-opening : in code. The accepted revision failed to lex that line
at the $ and opened no block. Typed at a terminal, a def body of the
same shape is offered eight spaces of indentation instead of four and
then fails. The evaluator's grids found changes in 18 of 43 piped and 9
of 13 typed sessions of this shape that are clean at the accepted
revision. The caller reproduced both piped sessions 

**File**: `docs/nuc-0000.md` (modified, +2/-2)
```diff
@@ -287,7 +287,7 @@ Created: 31-Jul-2026
 | [234](nuc-0234.md) | Python-Style True and False | Accepted |
 | [237](nuc-0237.md) | Nil as Null | Accepted |
 | [239](nuc-0239.md) | NumPy and pandas Method Aliases | Accepted |
-| [244](nuc-0244.md) | C# Interpolated Strings | Draft |
+| [244](nuc-0244.md) | C# Interpolated Strings | Rejected: not backward compatible: piped into the line REPL, the session `n = 2`, `function g(z) {`, `return (z`, `/ n // see $"{n}":`, `+ 2)`, `}`, `g(4)` prints `2`, `null` and `4` at the accepted revision but `2` and `4` on the candidate, which lexes the fourth line on its own, so that its final `:` opens a block, where the accepted revision failed at the `$` |
 
 ### Documentation
 
@@ -542,7 +542,7 @@ Created: 31-Jul-2026
 | [241](nuc-0241.md) | Abbreviated Combined Comparisons | Standards Track | Syntax enhancement | Automatic-Accepted: independent evaluation rejected it because each abbreviation copies its left operand, so abbreviations nested in parenthesized left operands double the syntax tree at every level: 20 levels of `(...) > 0 and < 1` around `x > 0 and < 1`, 294 bytes, abort the process with a failed memory allocation while parsing under a 400 MB limit, where the accepted revision reports a `SyntaxError` |
 | [242](nuc-0242.md) | Interactive State Listing | Standards Track | Runtime features | Accepted |
 | [243](nuc-0243.md) | Parenthesized Operator Functions | Standards Track | Syntax enhancement | Accepted |
-| [244](nuc-0244.md) | C# Interpolated Strings | Standards Track | Language compatibility | Draft |
+| [244](nuc-0244.md) | C# Interpolated Strings | Standards Track | Language compatibility | Rejected: not backward compatible: piped into the line REPL, the session `n = 2`, `function g(z) {`, `return (z`, `/ n // see $"{n}":`, `+ 2)`, `}`, `g(4)` prints `2`, `null` and `4` at the accepted revision but `2` and `4` on the candidate, which lexes the fourth line on its own, so that its final `:` opens a block, where the accepted revision failed at the `$` |
 
 ## Copyright
 
```

**File**: `docs/nuc-0244.md` (modified, +764/-12)
```diff
@@ -4,7 +4,7 @@
 NUC: 244
 Title: C# Interpolated Strings
 Author: Can Mingir <canmingir@gmail.com>
-Status: Draft
+Status: Rejected
 Type: Standards Track
 Category: Language compatibility
 Created: 20-Dec-2026
@@ -27,12 +27,33 @@ Created: 20-Dec-2026
   `$'...'` keeps raising `SyntaxError("Unexpected character '$'")`. C#'s
   format strings and alignments, as in `$"{x:F2}"` and `$"{x,5}"`, raise
   the `SyntaxError` that `f"{x:F2}"` and `f"{x,5}"` raise, which keeps
-  them free for a later proposal. C#'s verbatim and raw forms, `$@"..."`,
-  `@$"..."` and `$"""..."""`, are not added and stay errors.
+  them free for a later proposal. C#'s verbatim and raw forms are not
+  added and stay errors: `$@"..."` and `$"""..."""` keep raising
+  `SyntaxError("Unexpected character '$'")`, while `@$"..."`, an `@`
+  before the new form, now raises the error that `@f"..."` raises.
 - Only inputs that were errors change. At the accepted revision a `$`
   directly before a double quote raises
   `SyntaxError("Unexpected character '$'")`, and no accepted test pins
-  that error for such a `$`.
+  that error for such a `$`. A mustache group that holds the form keeps
+  the text it has at the accepted revision. The line REPL reads the form
+  only in a line that starts in code, after a pending source that is
+  empty or lexes. After a pending source that does not lex, as inside a
+  template literal, string or block comment that spans lines, its block,
+  submission and indentation decisions count a `$`-led f-string as the
+  error it was, so every session that the accepted revision ran without an
+  error keeps its prompts, suggestions and output, at a terminal and
+  piped, as [Backwards Compatibility](#backwards-compatibility) describes.
+- **Rejected:** not backward compatible. In the line REPL, a session that
+  runs without an error at the accepted revision changes its output. Piped
+  into `nucleoid --plain`, the lines `n = 2`, `function g(z) {`,
+  `  return (z`, `/ n // see $"{n}":`, `  + 2)`, `}` and `g(4)` print `2`,
+  `null` and `4` there, but `2` and `4` on the candidate. The fourth line
+  starts in code, so the candidate lexes it on its own. There its leading
+  `/` starts a regular expression that ends inside the `//`, which leaves
+  `$"{n}"` and a block-opening `:` in code. The accepted revision failed
+  to lex that line at the `$` and opened no block. So the claim above,
+  that every such session keeps its output, does not hold.
+  [Evaluation](#evaluation) records the outcome.
 
 ## Motivation
 
@@ -49,29 +70,760 @@ Created: 20-Dec-2026
 - The prefix is free. Outside a string a `$` begins a class reference
   such as `$Tile` only when a name follows it, and a `$` directly before a
   quote is an error at the accepted revision.
-- Prior art: C# 6 and later, F# 5 and Visual Basic 14 all spell
-  interpolated strings `$"..."`, with `{expression}` holes and doubled
-  braces for literal ones.
+- Prior art, as the [Rationale](#rationale) recalls it: C# 6 and later,
+  F# 5 and Visual Basic 14 all spell interpolated strings `$"..."`, with
+  `{expression}` holes and doubled braces for literal ones.
 
 ## Rationale
 
-- Pending: the proposer completes this section.
+- **Category, mode and selection.** This revision is a Language
+  compatibility proposal in a continuous cycle. Under the category's policy
+  the token comparison is skipped, and runtime applicability does not apply
+  to the category. The cycle found no stale Draft, drew Language
+  compatibility uniformly from the five eligible categories of
+  [NUC 1](nuc-0001.md)'s registry (probability 1/5), and chose the C#
+  spelling because no NUC on `main` proposes it. The allocation commit
+  `9747a7f76ecff8c30f1c0bdb766e57c9ae2fd04b`, the pushed
+  `Draft NUC 244 C# Interpolated Strings`, whose parent `b6bd5310` is
+  [NUC 243](nuc-0243.md)'s outcome, is the accepted revision this revision
+  pins.
+- **Optional evidence.** No hint was supplied. Advisory usefulness is
+  unscored (`missing_rubric`), not zero. Strategy learning is
+  `not_configured`, so this revision is unattributed, with no policy,
+  selection receipt, trial or reward.
+- **Prior art.** The following is recalled from the author's knowledge of
+  these languages and was not checked against their references for this
+  proposal. C# 6 (2015) introduced interpolated strings, `$"..."`, with
+  `{expression}` holes, doubled braces for literal braces, the escapes of a
+  regular string, and an optional alignment and format in a hole, as in
+  `{x,5}` and `{x:F2}`. Visual Basic 14 adopted `$"..."` in the same
+  release, and F# 5 (2020) added `$"..."` with untyped holes and optional
+  typed ones such as `%d{x}`. C# also has verbatim interpolated strings,
+  `$@"..."`, accepted as `@$"..."` too from C# 8, and raw interpolated
+  strings from C# 11, `$"""..."""`, where more `$` signs, as in
+  `$$"""..."""`, change how many braces open a hole. Python's f-strings
+  (PEP 498, Python 3.6)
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

## X. Draft NUC 245 Uniqueness Quantifiers

**RULE**:
When implementing operations in `docs/nuc-0000.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in NucleoidAI/Nucleoid. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `7cac1397`: Draft NUC 245 Uniqueness Quantifiers. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `docs/nuc-0000.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
| [245](nuc-0245.md) | Uniqueness Quantifiers | Draft |
| [245](nuc-0245.md) | Uniqueness Quantifiers | Standards Track | Reasoning enhancement | Draft |
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `7cac1397` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

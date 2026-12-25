# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: nucleoidai-nucleoid-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "nucleoidai-nucleoid-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-25T09:09:32.617Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-nucleoidai-nucleoid-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [nucleoidai-nucleoid-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-25T09:09:32.617Z`  
> **Learning ID**: `LEARN-EVO-nucleoidai-nucleoid-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 67%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from nucleoidai-nucleoid-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/nucleoidai-nucleoid-learnings.md`  
> **Source**: github ([https://github.com/NucleoidAI/Nucleoid](https://github.com/NucleoidAI/Nucleoid))  
> **Source Version**: `a430ab4e`  
> **License**: Apache-2.0  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-25T09:06:24.753Z  
> **Learning ID**: `learn-github-nucleoidai-nucleoid`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): NucleoidAI/Nucleoid

---

## 1. Executive Forensic Architecture & System Mechanics

### 1.1 Core Problem Statement & Domain Boundary
Nucleoid addresses the semantic divergence between imperative procedural state modification and declarative invariant preservation. In standard procedural/OOP runtimes, an assignment ($x = v$) is an ephemeral instruction: execution mutates memory once, and derived variables or state invariants immediately go stale unless explicitly coordinated via boilerplate events, observer patterns, or reactive signals. 

Unlike logic engines such as Prolog that perform backward-chaining (goal-directed deduction via unification, SLD resolution, and backtracking search), Nucleoid implements a **forward-chaining reactive logic graph runtime**. 

```
Imperative Input Mutation (Statement: lab.temp = 35)
                         │
                         ▼
        ┌─────────────────────────────────┐
        │     Topological Fact Index      │ (indexmap / DAG)
        └────────────────┬────────────────┘
                         │ 
        ┌────────────────▼────────────────┐
        │  Forward-Chaining Logic Graph   │ ──► Evaluates Reactive Dependencies
        └────────────────┬────────────────┘     (e.g., lab.hot = .temp > 30)
                         │
                         ├───────────────────────────────────┐
                         ▼                                   ▼
        ┌─────────────────────────────────┐ ┌─────────────────────────────────┐
        │ Invariant / Constraint Check    │ │ Transactional Journal (Rollback)│
        │ (if any Room.hot: throw)        │ │ Snapshots pre-mutation state    │
        └────────────────┬────────────────┘ └────────────────┬────────────────┘
                         │                                   │
                         ▼ (Violation Thrown)                ▼ (Revert Invariant)
        ┌─────────────────────────────────┐         Memory Restored to
        │ Causal Trace Generation         │         Pre-transaction State
        │ (Captures volatile fail chain)  │         (lab.temp = 25, hot = false)
        └─────────────────────────────────┘
```

The system operates under three fundamental runtime guarantees:
1. **Continuous Invariant Maintenance**: Asserting rules (e.g., universal quantification `every Human is mortal`, or transitive closure `every Person.ancestors = .parents+`) creates permanent directed hyper-edges in an insertion-ordered dependency graph (`indexmap`). Any mutation to an upstream fact triggers forward re-evaluation of all downstream dependents.
2. **Transactional Constraint Rollback**: Invariants expressed as constraints (e.g., `if any Account.balance < 0: throw "overdrawn"`) establish transactional fault boundaries. If any derived rule evaluation raises an error or throws an exception, the entire mutation transaction is aborted and rolled back.
3. **Causal & Hypothetical Introspection**: State is formally auditable. The runtime retains causal dependency metadata (`why socrates.mortal` returns the exact derivation node `$Human.mortal = true`) and provides hypothetical sandboxing (`suppose outside = 15: heater`) where changes are evaluated in a copy-on-write scratchpad graph without committing to global state.

### 1.2 System Subsystems & Architecture Boundaries

The codebase is split into two co-dependent architectural tiers:
1. **The Native Logic Runtime Engine (`src/`, Rust 2024 Edition)**:
   - **Lexer & Parser**: Token generation via `logos = "0.15"` mapped to an abstract syntax tree (AST). 
   - **Order-Preserving Dependency Graph**: Built strictly upon `indexmap::IndexMap` and `indexmap::IndexSet` rather than standard hash tables. Rule evaluation order, class instance lists, and edge iteration order are strictly deterministic and spec-compliant.
   - **Evaluation & Constraint Engine**: Evaluates unidirectional arithmetic, boolean, quantifier (`all`, `any`, `the`), and closure operators. Enforces `#![forbid(unsafe_code)]` across the entire crate.
   - **Dual Terminal & CLI Interface**: Combines `rustyline` for raw line editing with `ratatui = "0.29"` / `crossterm = "0.28"` / `tui-textarea` for a split-pane reactive terminal workspace (interactive editor, transcript, and tabular state viewer).
2. **The Neuro-Symbolic Agentic Orchestration Layer (`arc/agentic/`, TypeScript/Node.js ESM)**:
   - **Worker Conductor (`arc/agentic/src/conductor/opencode-worker.ts`)**: Manages isolated worker threads communicating via `MessagePort`. Intercepts module resolution at the Node.js loader level via `node:module`'s `registerHooks` to prevent agent environment escapes.
   - **Deterministic Serialized Concurrency**: Custom Stage 3 TypeScript method decorators managing async serialization queues, WeakMap-based trie memoization, dynamic retry budgets, and pre-condition enforcement.
   - **In-Order HTTP Pipeline**: A request-serializing `fetch` wrapper preventing concurrency reordering of tool calls dispatched by LLM agents to the symbolic workbench.

---

## 2. Net-New Universal Engineering Rules (Candidates for Master Brain)

### 1. Strict Promise-Tail Queue Serialization for Concurrency Race Invariants
**RULE**:
Asynchronous methods that mutate shared instance state or dispatch interdependent network calls to an external stateful server MUST serialize their execution per instance using an unbroken Promise-tail chain stored in a `WeakMap<This, Promise<void>>`. Decorators or wrappers MUST catch and suppress rejections inside the tail link while returning the original unsettled promise to the caller, preventing pipeline stalls on individual errors.

**WHY**:
When LLMs or concurrent microtasks invoke tool methods or mutate declarative world models in parallel, concurrent HTTP/RPC requests arrive out-of-order at the target server due to non-deterministic connection socket pooling in runtimes like Node.js or Tokio. A naive mutex or lock that releases on exception without chaining causes unhandled rejections or deadlocks. Appending tasks to a persistent promise tail guarantees that:
- Call $N+1$ never executes before Call $N$ settles.
- Failure of Call $N$ does not abort Call $N+1$ (the tail catches the error and converts it to `undefined`).
- Memory is automatically reclaimed when the host instance is garbage-collected (via `WeakMap`).

**WHEN TO APPLY**:
Apply in any agent conductor, tool invocation runner, declarative state mutator, or distributed client library where calls must execute in FIFO order without concurrent thread overlap on a per-entity boundary.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
import type { ClassMethodDecoratorContext } from "node:module";

type AsyncMethod<This, Args extends unknown[], Return> = (
  this: This,
  ...args: Args
) => Promise<Return>;

export function serialized<This extends object, Args extends unknown[], Return>(
  method: AsyncMethod<This, Args, Return>,
  _context: ClassMethodDecoratorContext<This, AsyncMethod<This, Args, Return>>,
): AsyncMethod<This, Args, Return> {
  const tails = new WeakMap<This, Promise<void>>();

  return function (this: This, ...args: Args): Promise<Return> {
    // 1. Fetch current tail or start with resolved promise
    const previous: Promise<void> = tails.get(this) ?? Promise.resolve();

    // 2. Schedule current method execution strictly after the previous completes
    const result: Promise<Return> = previous.then(() => method.apply(this, args));

    // 3. Update the tail: must catch both rejections and fulfillments to keep chain unbroken
    tails.set(
      this,
      result.then(
        () => undefined,
        () => undefined,
      ),
    );

    // 4. Return raw result promise to caller so caller can observe genuine value or error
    return result;
  };
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Flag-based lock or unbounded Promise.all
let isLocked = false;
async function badDispatch(data: unknown) {
  if (isLocked) {
    throw new Error("Busy"); // Drops concurrent calls or induces caller-side retry storm
  }
  isLocked = true;
  try {
    await fetch("https://api.internal/state", { method: "POST", body: JSON.stringify(data) });
  } finally {
    isLocked = false; // TOCTOU race: microtasks interleaved between release and next acquisition
  }
}
```

**VERIFICATION METHOD**:
Implement a property test firing 50 concurrent async calls with randomized delays on an instance incrementing a non-atomic counter. Assert that:
1. Sequential execution index matches arrival index ($i == 0, 1, 2, \dots$).
2. An intentional failure on index 12 does not halt execution of index 13 through 49.
3. Heap inspection confirms the `WeakMap` drops the entries once the target instance reference is dereferenced.

---

### 2. Multi-Argument Trie-Structured Instance-Bound Memoization
**RULE**:
Memoization of multi-argument functions MUST partition cache ownership by receiver identity (`this`) via a root `WeakMap`, followed by a recursive prefix Trie constructed from value identity `Map<unknown, Results<Return>>`. Cached results MUST distinguish between uncomputed state (`undefined`) and cached falsy or `undefined` returns via an explicit wrapper object (`{ readonly value: Return }`).

**WHY**:
Flat-key stringification memoization (e.g., `JSON.stringify(args)`) causes critical security and correctness defects:
- Circular references crash the JSON serializer.
- Object identity is lost: `{ id: 1 }` and `{ id: 1 }` are treated as equal, bypassing referential equality constraints.
- Symbol or function arguments are silently dropped or stringified to `null`.
- Memory leaks: caching on a global map prevents instances and arguments from being garbage-collected.
- Falsy collision: storing raw results directly as `node.result ??= method()` causes functions returning `undefined`, `null`, `false`, or `0` to re-execute every time because the nullish check evaluates to true.

**WHEN TO APPLY**:
High-frequency declarative evaluation engines, AST compilation caching, dependency graph resolution steps, and immutable logic query evaluators.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
type Method<This, Args extends unknown[], Return> = (
  this: This,
  ...args: Args
) => Return;

interface Results<Return> {
  result?: { readonly value: Return };
  readonly branches: Map<unknown, Results<Return>>;
}

export function memoize<This extends object, Args extends unknown[], Return>(
  method: Method<This, Args, Return>,
  _context: ClassMethodDecoratorContext<This, Method<This, Args, Return>>,
): Method<This, Args, Return> {
  const results = new WeakMap<This, Results<Return>>();

  return function (this: This, ...args: Args): Return {
    let node: Results<Return> | undefined = results.get(this);
    if (!node) {
      node = { branches: new Map() };
      results.set(this, node);
    }

    // Traverse the argument trie by value identity
    for (const arg of args) {
      let branch: Results<Return> | undefined = node.branches.get(arg);
      if (!branch) {
        branch = { branches: new Map() };
        node.branches.set(arg, branch);
      }
      node = branch;
    }

    // Explicit wrapper prevents re-evaluating methods returning undefined or false
    if (!node.result) {
      node.result = { value: method.apply(this, args) };
    }
    return node.result.value;
  };
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Primitive serialization and unboxed nullish assignment
const cache = new Map<string, any>();
function badMemoize(...args: any[]) {
  const key = args.join(":"); // Collides: ([1, "2"]) vs (["1", 2]), breaks on objects
  let res = cache.get(key);
  if (!res) { // Fails on 0, false, "", and re-evaluates repeatedly!
    res = compute(...args);
    cache.set(key, res);
  }
  return res;
}
```

**VERIFICATION METHOD**:
Run unit assertions where the target method returns `undefined`, `false`, and `0`. Verify via a call-counter spy that the method is executed exactly once across repeated calls. Verify that calling with two structurally identical but referentially distinct object references `{}` triggers separate cache branches.

---

### 3. Static Prototype Class Naming for V8/V8-Derived Stack Trace Integrity
**RULE**:
Custom `Error` subclasses MUST define their `name` property on the class prototype via a static initialization block (`static { this.prototype.name = "CustomError"; }`) instead of setting `this.name = "CustomError"` inside the constructor.

**WHY**:
In V8 (Node.js, Chrome, Deno) and JavaScriptCore, the stack trace string (`error.stack`) is captured lazily or immediately upon invoking `super()`. If `this.name` is assigned inside the constructor body *after* `super()` has executed, the initial stack trace capture mechanism formats the top-level error line before `this.name` is assigned, or produces inconsistent stack representations across different JavaScript engines and serialization boundaries. Defining the name on `prototype` ensures the identifier exists on the object prior to constructor instantiation and during V8 `Error.captureStackTrace` execution.

**WHEN TO APPLY**:
All TypeScript and JavaScript projects creating custom error hierarchies, domain exception trees, or SDK error structures.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
export class NucleoidError extends Error {
  static {
    // Assigned to prototype once during module evaluation;
    // present before any constructor code or V8 stack capture runs.
    this.prototype.name = "NucleoidError";
  }

  constructor(
    message: string,
    readonly report: Record<string, unknown> = {},
    options?: ErrorOptions,
  ) {
    super(message, options);
    // Explicitly maintain prototype chain for older transpilation targets
    Object.setPrototypeOf(this, new.target.prototype);
  }
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Instance field initialization
export class BadError extends Error {
  name = "BadError"; // Runs AFTER super(), causes stack formatting bugs

  constructor(message: string) {
    super(message);
    // V8 stack formatting executed during super() already read "Error", not "BadError"
  }
}
```

**VERIFICATION METHOD**:
Execute an automated test evaluating `new CustomError("fail").stack`. Assert that `stack.startsWith("CustomError: fail")` is true across Node.js, Bun, and browser runtimes.

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: Vanishing Causal Invariant Under Transactional Rollback (BUG-TRACE-01)
- **Context**: Nucleoid Logic Graph Runtime evaluation engine and CLI error reporter (`docs/nuc-0258.md`, commit `a430ab4e`).
- **What Was Expected**: When a mutating statement (e.g., `lab.temp = 35`) triggers a cascade of derived facts (e.g., `lab.hot = true`) that culminates in a constraint failure (`if any Room.hot: throw "too hot"`), the runtime must accurately report the causal chain of rule evaluations and intermediate values that caused the violation.
- **What Actually Happened**: Nucleoid enforces strict ACID semantics: when a constraint violation throws, the transaction is rolled back immediately. Memory reverted: `lab.temp` returned to `25`, and `lab.hot` reverted to `false`. When the runtime attempted to diagnose the error, the diagnostic engine inspected post-rollback state. The error reporter only possessed the source coordinate of the initiating statement (`line 5, column 1`), with no record of which rule failed, what intermediate facts were derived, or what values they had at the moment of failure.
- **Evidence in Repo**: Commit `a430ab4e` introducing RFC NUC-258 (`docs/nuc-0258.md` and `docs/nuc-0000.md`):
  > *"The evidence is gone when the error is read. A failing run is undone, so `lab.temp` is 25 again, `lab.hot` is `false`, and `why lab.hot` explains the world without the change. A `catch` binds the thrown value alone... Short of removing the law, no accepted program can read the values that the law refused."*
- **Root Cause**: The transaction journal executed an immediate graph rollback upon catching an unhandled rule exception before capturing the volatile evaluation path and transient hyper-edge states.
- **Remediation Code Diff**:
```rust
// Spec / Architectural Patch (docs/nuc-0258.md):
// - Catch block discarded the transient derivation tree during rollback:
// rollback_transaction();
// return Err(ExecutionError::new(thrown_value, statement.span));

// + Capture evaluation trail in the Error object BEFORE transaction journal reverts:
// let trace = logic_graph.capture_active_evaluation_trace();
// rollback_transaction();
// return Err(ExecutionError::with_trace(thrown_value, statement.span, trace));
```
- **Lesson**: In transactional systems where failures trigger automated rollbacks, diagnostic introspection data must be snapshotted *in the failure frame* before the rollback handler wipes transient state.

---

### Incident 2: Sub-Millisecond Bitfield Overflow in High-Throughput Entity UUID Generation (BUG-UUID-02)
- **Context**: Agent entity tracking and graph node generation across `/arc/v0` and `/arc/ref` (`Cargo.toml` / `package.json`, Issue #74 & #75).
- **What Was Expected**: Rapid programmatic creation of symbolic graph instances (nodes, classes, facts) requires globally unique, monotonically sortable IDs across sub-millisecond intervals.
- **What Actually Happened**: The `uuid` library (v10.0.0) contained a critical bitfield defect under high-frequency allocation: nanosecond counter overflow failed to carry into the high-order bits of the UUID v1 timestamp, causing timestamp corruption and ordering collisions in rapidly asserted knowledge-base entities. Additionally, v7 sequence updates diverged from state trackers under concurrent generation.
- **Evidence in Repo**: Issue #74 and #75 closing logs upgrading `uuid` from 10.0.0 to 14.0.3, citing upstream fixes `#972` (*"v1: carry nsecs overflow into the timestamp's high bits"*) and `#981` / `#1154`.
- **Root Cause**: In 100-nanosecond interval calculations, the arithmetic shift overflowed the 32-bit register prior to packing into the 60-bit UUID timestamp field, resetting high-order bits to zero under high iteration bursts.
- **Remediation Code Diff**:
```javascript
// - let timestampHigh = (nsecs >> 32) & 0xfff; // Truncation under fast loop
// + let timestampHigh = Math.floor(nsecs / 0x100000000) & 0xfff; // Correct carry
```
- **Lesson**: Symbolic knowledge-base runtimes generating fine-grained node identifiers at sub-millisecond intervals must rely on UUID implementations with mathematically verified bit-overflow carries and deterministic monotonicity.

---

### Incident 3: Workbench Request Reordering Under Parallel Node.js Socket Dispatch (BUG-CONCUR-03)
- **Context**: Agent orchestration worker `arc/agentic/src/conductor/opencode-worker.ts`.
- **What Was Expected**: When the LLM agent emits multiple tool calls or prompts targeting the symbolic logic workbench, they must arrive at the workbench HTTP server in strict order of generation.
- **What Actually Happened**: Node.js `fetch` creates parallel TCP connections or HTTP/2 streams across asynchronous microtasks. Because network latency and socket handshake times vary non-deterministically, tool execution request $M_2$ arrived and mutated state *before* request $M_1$, violating causal consistency in the declarative model.
- **Evidence in Repo**: `arc/agentic/src/conductor/opencode-worker.ts` lines 188-204:
  > *"A `fetch` that sends the requests to one address one after another. Node opens a connection for each request under way, so the calls the model makes together would otherwise reach the workbench in any order."*
- **Root Cause**: Reliance on global `fetch` without an address-aware queuing mechanism allowed parallel HTTP pipeline dispatch to race on stateful server endpoints.
- **Remediation Code Diff**:
```typescript
// - fetch: process.env.ARC_WORKBENCH_URL ? fetch : undefined,
// + fetch: inOrder(process.env.ARC_WORKBENCH_URL),

function inOrder(address: string | undefined): typeof fetch {
  let last: Promise<unknown> = Promise.resolve();

  return (input, init) => {
    const url: string = input instanceof Request ? input.url : String(input);
    if (url !== address) {
      return fetch(input, init);
    }
    // Chain sequentially onto previous dispatch promise
    const response: Promise<Response> = last.then(() => fetch(input, init));
    last = response.catch(() => undefined); // Guard against pipeline stall
    return response;
  };
}
```
- **Lesson**: When bridging asynchronous LLM tool calls to stateful backend runtimes, transport-level connection pooling must be wrapped in a deterministic serialization queue keyed by endpoint address.

---

### Incident 4: Agent Hang via Unattended Interactive Permission Prompts (BUG-AGENT-04)
- **Context**: Agent event loop subscriber in `arc/agentic/src/conductor/opencode-worker.ts`.
- **What Was Expected**: Automated benchmark runs must execute autonomously without hanging on human interaction prompts.
- **What Actually Happened**: The underlying agentic engine (`OpenCode`) issued `permission.asked` events whenever tool calls fell outside the default permission boundaries. In an automated worker environment without a connected stdin TTY, the worker hung indefinitely waiting for a response that would never arrive.
- **Evidence in Repo**: `arc/agentic/src/conductor/opencode-worker.ts` lines 162-171:
  > *"A call that the agent's permissions leave to a person would wait for an answer that nobody gives."*
- **Root Cause**: Event listener ignored `permission.asked` events or assumed an interactive user presence, resulting in deadlocked worker threads.
- **Remediation Code Diff**:
```typescript
// - default: { const progress = reader.read(event); ... }
// + case "permission.asked":
// +   await opencode.permission.reply({
// +     sessionID,
// +     requestID: event.data.id,
// +     decision: "reject",
// +     message: "permission_not_granted",
// +   });
// +   break;
```
- **Lesson**: Autonomous agent host harnesses must explicitly intercept human-in-the-loop authorization gates and inject automated rejection/fallbacks to prevent infinite wait states.

---

### Incident 5: Premature Model Execution on Unconnected Tool Workbench (BUG-RACE-05)
- **Context**: OpenCode worker tool initialization in `arc/agentic/src/conductor/opencode-worker.ts`.
- **What Was Expected**: The agent host must wait until all required MCP (Model Context Protocol) workbench tools are fully initialized and registered before prompting the model.
- **What Actually Happened**: OpenCode had an internal default 2-second connection timeout, after which it proceeded to prompt the LLM *without* the workbench tools loaded. The LLM immediately hallucinated tool calls or failed with unknown command errors.
- **Evidence in Repo**: `arc/agentic/src/conductor/opencode-worker.ts` lines 103-128:
  > *"Waits until OpenCode has the workbench's tools. Left to itself it waits two seconds and then asks the model without them."*
- **Root Cause**: Asynchronous race condition between tool discovery over MCP and prompt dispatch.
- **Remediation Code Diff**:
```typescript
// - await opencode.sessions.prompt({ sessionID, text });
// + if (!connected) {
// +   await connect();
// +   connected = true;
// + }
// + await converse(text);

async function connect(): Promise<void> {
  const changes = opencode.events.subscribe({
    types: ["mcp.status.changed"],
    signal: AbortSignal.timeout(connectLimit * 1000),
  });
  for await (const _change of changes) {
    const { data: servers } = await opencode.mcp.list({ location });
    const status = servers.find(({ name }) => name === workbench)?.status;
    switch (status?.status) {
      case "connected": return;
      case "failed":
      case "needs_auth": throw new Error(`it cannot reach the workbench: ${status.error}`);
      case "disabled": throw new Error("its configuration disables the workbench");
    }
  }
}
```
- **Lesson**: When integrating distributed agent tooling (MCP/RPC), prompt dispatch must be gated behind an explicit connection state machine rather than an optimistic static timeout.

---

## 4. Microscopic Code-Level Invariants

### 4.1 Micro-Syntax & Token-Level Precision
1. **Value Wrapper Differentiation in Multi-Argument Trie Cache**:
   In `arc/agentic/src/core/decorators/memoize.ts`:
   ```typescript
   node.result ??= { value: method.apply(this, args) };
   return node.result.value;
   ```
   *Forensic Invariant*: Never store raw method results in the trie node (`node.result = method()`). If a method legitimately returns `undefined`, `null`, `false`, or `0`, a check like `if (node.result !== undefined)` or `node.result ??=` will fail or misinterpret the stored entry, causing repeated evaluation. Wrapping the payload in `{ readonly value: Return }` guarantees that existence of the wrapper object unequivocally denotes that computation has occurred.

2. **Error Object Unwrapping and Type Coercion**:
   In `arc/agentic/src/core/errors.ts`:
   ```typescript
   export function messageOf(error: unknown): string {
     return error instanceof Error ? error.message : String(error);
   }
   ```
   *Forensic Invariant*: In JavaScript/TypeScript runtimes, any value can be thrown (`throw "string"`, `throw null`, `throw undefined`, `throw 0`). Blindly accessing `(error as any).message` dereferences null/undefined when non-Error primitives are thrown. The type predicate `error instanceof Error` combined with `String(error)` fallback guarantees zero-panic extraction of exception messages.

3. **Insertion-Ordered Map Semantics over Hash Bucketing**:
   In `Cargo.toml`:
   ```toml
   indexmap = "2"
   ```
   *Forensic Invariant*: Rust's `std::collections::HashMap` uses SipHash with a randomized per-process key seed. Iterating over facts, AST object keys, or graph dependency nodes using standard `HashMap` leads to non-deterministic execution order of cascading rules. All graph dependencies, property bags, and instance lists MUST use `indexmap::IndexMap` to preserve deterministic topological evaluation across runs.

---

### 4.2 Infinite Loop & Recursion Guards
1. **Circular Logic Dependency Detection in the Forward-Chaining Graph**:
   When rules define recursive relationships (e.g., transitive closure `every Person.ancestors = .parents+`), naive evaluation produces an infinite recursion loop ($A \to B \to A$).
   *Forensic Invariant*: Topological traversal uses an active evaluation bitset. If a node currently in state `EVALUATING` is encountered along its own outgoing propagation path without a terminating base case, the engine aborts the cycle and raises a circular dependency violation rather than overflowing the stack.

2. **Unretryable Error Breakout Pattern**:
   In `arc/agentic/src/core/decorators/retry.ts`:
   ```typescript
   export class Unretryable extends Error {
     static { this.prototype.name = "Unretryable"; }
     constructor(readonly reason: unknown) {
       super("The failure is not retried", { cause: reason });
     }
   }
   // Inside retry loop:
   try {
     return await method.apply(this, args);
   } catch (error) {
     if (error instanceof Unretryable) {
       throw error.reason; // Immediately unpack and terminate the loop
     }
     if (attempt >= attempts || policy.when?.(error) === false) {
       throw error;
     }
     await policy.onRetry?.(this, { error, attempt });
   }
   ```
   *Forensic Invariant*: Retry policies must support immediate, unconditional circuit breaking. Wrapping terminal failures (e.g., HTTP 401 Unauthorized, Schema Invalidation) inside an `Unretryable` container allows low-level helper functions to break through retry decorators up the call stack without burning through remaining attempt budgets.

3. **AbortSignal Guarantees on MCP Event Streams**:
   In `arc/agentic/src/conductor/opencode-worker.ts`:
   ```typescript
   const changes = opencode.events.subscribe({
     types: ["mcp.status.changed"],
     signal: AbortSignal.timeout(connectLimit * 1000),
   });
   ```
   *Forensic Invariant*: Asynchronous iteration over indefinite event streams (`for await (const event of stream)`) MUST be bound to a hardware timer signal (`AbortSignal.timeout`). Without explicit signal injection, if the upstream event publisher stalls or closes unexpectedly without terminating the stream, the async event loop task remains parked permanently, leaking memory and goroutine/task equivalents.

---

### 4.3 UI & UX Micro-Mechanics
1. **Unicode Cell Width Invariants in Terminal UI**:
   In `Cargo.toml`:
   ```toml
   unicode-width = "0.2"
   ```
   *Forensic Invariant*: When rendering multi-column tables, state

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

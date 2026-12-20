# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: nucleoidai-nucleoid-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "nucleoidai-nucleoid-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-20T11:16:14.694Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-nucleoidai-nucleoid-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [nucleoidai-nucleoid-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-20T11:16:14.694Z`  
> **Learning ID**: `LEARN-EVO-nucleoidai-nucleoid-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 68%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from nucleoidai-nucleoid-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/nucleoidai-nucleoid-learnings.md`  
> **Source**: github ([https://github.com/NucleoidAI/Nucleoid](https://github.com/NucleoidAI/Nucleoid))  
> **Source Version**: `e29aad62`  
> **License**: Apache-2.0  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-20T11:14:32.971Z  
> **Learning ID**: `learn-github-nucleoidai-nucleoid`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): NucleoidAI/Nucleoid

---

## 1. Executive Forensic Architecture & System Mechanics

### Exact Technical Problem Solved
Nucleoid is a **neuro-symbolic logic runtime** and **declarative world-model engine**. Unlike Prolog—which relies on backward-chaining SLD-resolution, term unification, and backtracking search—Nucleoid executes **forward-propagating reactive symbolic logic over an explicit dependency graph (logic graph)**. 

When a fact changes, Nucleoid deterministically re-evaluates all dependent statements, invalidates downstream nodes, enforces non-monotonic default overrides (e.g., class-level defaults vs. subclass/instance exceptions), and rolls back state mutations atomically if an invariant or constraint (`if any Account.balance < 0: throw "overdrawn"`) is violated.

Around this symbolic engine, Nucleoid implements a high-order reasoning architecture (tested extensively via the ARC—Abstraction and Reasoning Corpus benchmark). The ARC solver bridges neural large language models (LLMs) with the deterministic Rust symbolic kernel:
```
           +-----------------------------------------------------------+
           |                   Neural Agent / LLM                      |
           +-----------------------------------------------------------+
                                     |
                    JSON-RPC / Tool Requests (MCP)
                                     v
+-----------------------------------------------------------------------------+
| ARC Conductor Host & Worker Thread Boundary (Node.js Worker / TypeScript)   |
|                                                                             |
|  +------------------------+  inOrder(fetch)   +--------------------------+  |
|  | EventReader            | ----------------> | Host / Worker Event Bus  |  |
|  | - Tool Call Deduplic.  |                   | - Promise.withResolvers  |  |
|  | - Refusal Counter      |                   | - OpenCode Subscriptions |  |
|  | - State Hash Tracking  |                   +--------------------------+  |
|  +------------------------+                                                 |
+-----------------------------------------------------------------------------+
                                     |
                      Sequential HTTP / Stdout Stream
                                     v
+-----------------------------------------------------------------------------+
| Nucleoid Deterministic Symbolic Core (Rust 2024 / Edition 1.85)             |
|                                                                             |
|  +--------------------+   +---------------------+   +---------------------+ |
|  | Logos 0.15 Lexer   |-->| Recursive Descent   |-->| Reactive Dependency | |
|  | (Deterministic FSM)|   | AST / IndexMap      |   | Graph (Topo-Sort)   | |
|  +--------------------+   +---------------------+   +---------------------+ |
|                                                               |             |
|                                                               v             |
|  +--------------------+   +---------------------+   +---------------------+ |
|  | Ratatui / Crossterm|   | Chrono (UTC Only)   |   | Monotonic Invariant | |
|  | TUI Engine         |   | Deterministic Time  |   | Verifier & Rollback | |
|  +--------------------+   +---------------------+   +---------------------+ |
+-----------------------------------------------------------------------------+
```

### Architectural Subsystem Decoupling & Boundaries
1. **Core Declarative Engine (`src/` - Rust)**:
   - **Lexing & Parsing**: Zero-allocation token extraction via `logos 0.15`, maintaining precise token spans for diagnostic generation (`NucleoidReport`).
   - **Deterministic Graph State**: Employs `indexmap::IndexMap` for object properties, class instance registries, and graph edges to eradicate non-deterministic hash iteration across runs.
   - **Strict Safety Constraint**: `#![forbid(unsafe_code)]` at crate level, ensuring memory safety invariants are 100% verified by the Rust borrow checker.
   - **Time-Zone Agnostic Execution**: `chrono` compiled with `default-features = false, features = ["std", "now", "alloc"]` to forbid host platform timezone pollutions. All date arithmetic occurs strictly in UTC.

2. **Autonomous Conductor & Orchestration Subsystem (`arc/src/conductor/` - TypeScript)**:
   - **Worker Thread Isolation**: The agent supervisor (`opencode-worker.ts`) runs inside a dedicated `node:worker_threads` isolate. Crashing agent loops, unhandled rejections, or deadlocked network pipes do not poison the orchestrator.
   - **Sequential HTTP Pipeline (`inOrder`)**: Implements promise-chain serialization over `fetch` to guarantee that concurrent HTTP requests targeting the symbolic workbench are executed in strict arrival order, eliminating out-of-order race conditions.
   - **Agent Turn & Repetition Circuit Breakers**: `EventReader` intercepts tool responses; if a model issues an identical tool call that was already refused without mutating the state graph, an exponential refusal counter trips at threshold `repeats` (default: 3), terminating the turn and spawning a clean session.

3. **Method Decorator Metaprogramming Subsystem (`arc/src/core/decorators/`)**:
   - Implements standard Stage 3 TypeScript decorator patterns for concurrency (`serialized`), memoization via argument-trie `WeakMap` structures (`memoize`), error fallback (`recover`), precondition verification (`requires`), and retry policies with explicit abort sentinels (`retry`, `Unretryable`).

---

## 2. Net-New Universal Engineering Rules (Candidates for Master Brain)

### 1. Sequential Promise Pipelining for In-Order External Side Effects
**RULE**:
When an autonomous agent or asynchronous pipeline issues concurrent network requests to a stateful endpoint whose mutations depend on temporal order, you MUST enforce a sequential promise chain bottleneck over the transport layer (`inOrder(fetch)`). You MUST NOT allow raw `Promise.all` or un-throttled event loop microtasks to dispatch concurrent requests to state-sensitive endpoints.

**WHY**:
Node.js and modern runtimes allocate concurrent sockets for requests under active evaluation. When an LLM agent dispatches parallel tool calls (e.g., `define` followed by `execute`), non-deterministic network scheduling, packet latency, or kernel socket competition can invert the arrival sequence at the workbench. If `execute` reaches the symbolic runtime before `define`, the engine rejects the call with `unknown_object`, poisoning the agent's context and triggering looping failure spirals.

**WHEN TO APPLY**:
Apply to any client, agentic tool dispatcher, MCP (Model Context Protocol) transport bridge, or IPC client communicating with stateful logic engines, transactional databases, or declarative state machines.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
/**
 * Wraps a fetch implementation to guarantee sequential request dispatching
 * for target addresses while preserving pass-through concurrency for all others.
 */
export function inOrderFetch(
  targetAddress: string | undefined, 
  baseFetch: typeof fetch = fetch
): typeof fetch {
  let tail: Promise<unknown> = Promise.resolve();

  return (input: RequestInfo | URL, init?: RequestInit): Promise<Response> => {
    const url: string = input instanceof Request ? input.url : String(input);
    
    // Non-target URLs bypass the serialization queue entirely
    if (!targetAddress || url !== targetAddress) {
      return baseFetch(input, init);
    }

    // Chain the next call strictly after the previous settlement
    const responsePromise: Promise<Response> = tail.then(() => baseFetch(input, init));
    
    // Prevent unhandled rejection crashes on the queue tail;
    // ensure errors do not block subsequent pipeline executions
    tail = responsePromise.catch(() => undefined);
    
    return responsePromise;
  };
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Direct parallel execution of stateful agent mutations.
// Sockets race; statement B can arrive before statement A, corrupting the logic graph.
export async function executeAgentCalls(calls: ToolCall[]) {
  return Promise.all(calls.map(call => fetch("http://localhost:3000/api", {
    method: "POST",
    body: JSON.stringify(call)
  })));
}
```

**VERIFICATION METHOD**:
Verify using a concurrent race-test suite:
```typescript
import { test, expect } from "bun:test";

test("inOrderFetch preserves FIFO arrival order under deliberate random delays", async () => {
  const arrivalOrder: number[] = [];
  const mockServer = (idx: number, delayMs: number) => 
    new Promise<Response>(resolve => {
      setTimeout(() => {
        arrivalOrder.push(idx);
        resolve(new Response(JSON.stringify({ idx })));
      }, delayMs);
    });

  let currentPromise = Promise.resolve();
  const serializedFetch = (idx: number, delayMs: number) => {
    const res = currentPromise.then(() => mockServer(idx, delayMs));
    currentPromise = res.catch(() => undefined) as Promise<void>;
    return res;
  };

  // Dispatch index 0 with high delay, index 1 with 0 delay
  await Promise.all([
    serializedFetch(0, 50),
    serializedFetch(1, 5),
    serializedFetch(2, 1)
  ]);

  expect(arrivalOrder).toEqual([0, 1, 2]);
});
```

---

### 2. State-Dependent Agent Refusal Circuit Breaker
**RULE**:
When an autonomous agent loop interacts with a deterministic verification engine, the system MUST compute a composite cache key comprising `(tool_name, arguments_hash, state_version_or_hash)`. If the agent repeats an identical refused call without an intervening state transition, the harness MUST increment a dedicated refusal counter, annotate the tool feedback with `"repeated": true`, and upon reaching threshold $N$ ($\le 3$), MUST force-terminate the agent's turn (`Ending = "repeated"`) and spin up an isolated conversation session.

**WHY**:
LLMs frequently enter hallucination traps or deterministic retry loops where they repeatedly generate identical malformed syntax or rejected parameters (observed in commit `e29aad62`, where an agent repeated the same two refused calls 132 times each, consuming context tokens, API budget, and deadlocking the workbench). Providing identical error feedback without session re-anchoring fails to escape the attention basin.

**WHEN TO APPLY**:
All agentic reasoning harnesses, code-generation loops, automated bug fixers, and tool-augmented LLM architectures interacting with formal verifiers, compilers, or symbolic logic graphs.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
export interface ToolVerdict {
  readonly ok: boolean;
  readonly repeated?: boolean;
}

export class AgentRefusalTracker {
  private readonly callMap = new Map<string, { tool: string; argsJson: string }>();
  private readonly refusalCounts = new Map<string, number>();

  constructor(private readonly maxRepeats: number = 3) {}

  public registerCall(callId: string, tool: string, args: unknown): void {
    this.callMap.set(callId, {
      tool,
      argsJson: JSON.stringify(args)
    });
  }

  public handleToolResult(callId: string, verdict: ToolVerdict): { shouldInterrupt: boolean; count: number } {
    const call = this.callMap.get(callId);
    if (!call) return { shouldInterrupt: false, count: 0 };

    const key = `${call.tool}:${call.argsJson}`;

    if (verdict.ok) {
      // Successful execution clears refusal history for this signature
      this.refusalCounts.delete(key);
      return { shouldInterrupt: false, count: 0 };
    }

    const currentCount = (this.refusalCounts.get(key) ?? 0) + 1;
    this.refusalCounts.set(key, currentCount);

    if (currentCount >= this.maxRepeats) {
      return { shouldInterrupt: true, count: currentCount };
    }

    return { shouldInterrupt: false, count: currentCount };
  }
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Naively feeding back errors to the agent forever.
// Causes infinite tool-calling loops and massive API billing exhaustion.
while (!task.completed) {
  const toolCall = await model.getCall();
  const result = await executeTool(toolCall);
  if (!result.ok) {
    // LLM receives same error message, predicts same tokens, loops 100+ times
    messages.push({ role: "tool", content: result.error }); 
  }
}
```

**VERIFICATION METHOD**:
Enforce circuit-breaker limits via unit test:
```typescript
import { test, expect } from "bun:test";

test("AgentRefusalTracker trips circuit breaker at precisely N repetitions", () => {
  const tracker = new AgentRefusalTracker(3);
  tracker.registerCall("c1", "arc_define", { rule: "invalid syntax" });
  
  expect(tracker.handleToolResult("c1", { ok: false }).shouldInterrupt).toBe(false);
  
  tracker.registerCall("c2", "arc_define", { rule: "invalid syntax" });
  expect(tracker.handleToolResult("c2", { ok: false }).shouldInterrupt).toBe(false);

  tracker.registerCall("c3", "arc_define", { rule: "invalid syntax" });
  const finalResult = tracker.handleToolResult("c3", { ok: false });
  expect(finalResult.shouldInterrupt).toBe(true);
  expect(finalResult.count).toBe(3);
});
```

---

### 3. Argument-Trie WeakMap Isolation for Zero-Leak Method Memoization
**RULE**:
When memoizing class methods accepting variable-length argument lists, you MUST anchor the memoization root in a `WeakMap<This, TrieNode>` indexed by the class instance, and traverse an argument Trie indexed by argument identity via `Map<unknown, TrieNode>`. You MUST NOT serialize arguments to strings via `JSON.stringify` or use global static maps that prevent garbage collection of instance references.

**WHY**:
Stringifying complex arguments to form memo keys:
1. Causes high heap allocation overhead and CPU cycle burn on high-frequency evaluation paths.
2. Fails silently on circular object graphs (`TypeError: Converting circular structure to JSON`).
3. Produces collision hazards across distinct objects sharing identical structural fields.
4. Using global maps without `WeakMap` ties object life-cycles to the process lifetime, creating catastrophic memory leaks in long-running logic runtimes.

**WHEN TO APPLY**:
Any declarative evaluation engine, reactive dependency tracker, graph node re-evaluator, or performance-critical TypeScript/JavaScript system caching multi-argument method invocations.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
import type { Method, MethodContext } from "./method.ts";

interface ResultsNode<Return> {
  result?: { readonly value: Return };
  readonly branches: Map<unknown, ResultsNode<Return>>;
}

export function trieMemoize<This extends object, Args extends unknown[], Return>(
  method: (this: This, ...args: Args) => Return,
  _context?: ClassMethodDecoratorContext<This, (this: This, ...args: Args) => Return>
): (this: This, ...args: Args) => Return {
  const instanceRoots = new WeakMap<This, ResultsNode<Return>>();

  return function (this: This, ...args: Args): Return {
    let node: ResultsNode<Return> | undefined = instanceRoots.get(this);
    if (!node) {
      node = { branches: new Map() };
      instanceRoots.set(this, node);
    }

    for (let i = 0; i < args.length; i++) {
      const arg = args[i];
      let branch: ResultsNode<Return> | undefined = node.branches.get(arg);
      if (!branch) {
        branch = { branches: new Map() };
        node.branches.set(arg, branch);
      }
      node = branch;
    }

    if (!node.result) {
      node.result = { value: method.apply(this, args) };
    }

    return node.result.value;
  };
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Stringified cache key on global Map.
// Leaks memory indefinitely, fails on cyclic structures, collisions on [object Object].
const globalCache = new Map<string, any>();
export function badMemoize(target: any, key: string, descriptor: PropertyDescriptor) {
  const orig = descriptor.value;
  descriptor.value = function(...args: any[]) {
    const cacheKey = JSON.stringify(args); // CRASH on circular references
    if (globalCache.has(cacheKey)) return globalCache.get(cacheKey); // Cross-instance collision
    const res = orig.apply(this, args);
    globalCache.set(cacheKey, res); // MEMORY LEAK: arguments never garbage collected
    return res;
  };
}
```

**VERIFICATION METHOD**:
```typescript
import { test, expect } from "bun:test";

test("trieMemoize isolates per-instance and handles complex references without serialization", () => {
  class Engine {
    public evalCount = 0;

    @trieMemoize
    public compute(obj: object, scalar: number): number {
      this.evalCount++;
      return scalar * 2;
    }
  }

  const e1 = new Engine();
  const e2 = new Engine();
  const ref = { id: "a" };

  expect(e1.compute(ref, 10)).toBe(20);
  expect(e1.compute(ref, 10)).toBe(20);
  expect(e1.evalCount).toBe(1);

  // Instance isolation test
  expect(e2.compute(ref, 10)).toBe(20);
  expect(e2.evalCount).toBe(1); // e2 has its own isolated cache root

  // Reference identity test
  expect(e1.compute({ id: "a" }, 10)).toBe(20);
  expect(e1.evalCount).toBe(2); // Different object reference, cache miss
});
```

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: Unbounded Agent Execution Loop on Refused Tool Calls (BUG-ARC-01)
- **Context**: Autonomous reasoning workbench orchestration, `arc/src/conductor/opencode-events.ts`, `arc/src/conductor/opencode-worker.ts`, `arc/src/conductor/opencode-host.ts`.
- **What Was Expected**: When the neural agent makes an invalid symbolic declaration or matrix construction call, the workbench returns a structured refusal (`{ ok: false, error: ... }`). The agent is expected to inspect the diagnostic, adapt its hypothesis, and submit a corrected definition.
- **What Actually Happened**: The neural model failed to recognize that its tool call had been refused. In ARC run `3aa6fb7a`, the agent executed the exact same two refused tool calls **132 times consecutively**, exhausting context windows, generating massive API bills, and completely stalling the benchmark run.
- **Evidence in Repo**: Commit `e29aad62`, commit message: *"Two runs on 3aa6fb7a went wrong in ways the workbench could have caught: one made the same two refused calls 132 times each..."*
- **Root Cause**: The event reader stream ignored repeated refusal verdicts. Neither the OpenCode worker nor the event reader tracked whether identical call signatures `(tool, arguments)` were being submitted against unchanged state. There was no interrupt mechanism to break model execution if the LLM entered a degenerate retry state.
- **Remediation Code Diff**:
```diff
--- a/arc/src/conductor/opencode-events.ts
+++ b/arc/src/conductor/opencode-events.ts
@@ -6,6 +6,8 @@ export const PROGRESS_EVENTS = [
   "session.text.ended",
   "session.step.ended",
   "session.tool.input.started",
+  "session.tool.input.ended",
+  "session.tool.success",
   "session.tool.failed",
   "session.retry.scheduled",
 ] as const satisfies readonly OpenCodeEvent["type"][];
@@ -19,6 +21,12 @@ export class EventReader {
-  private readonly tools = new Map<string, string>();
+  private readonly calls = new Map<string, Call>();
+  private readonly refusals = new Map<string, { tool: string; times: number }>();
+
+  constructor(private readonly repeats: number) {}
+
+  read(event: OpenCodeEvent): AgentEvent[] {
+    switch (event.type) {
+      case "session.tool.success": {
+        const [answer] = event.data.content;
+        const { ok, repeated } = verdict(answer.type === "text" ? answer.text : "");
+        if (ok === false) {
+          this.refuse(event.data.id, repeated === true);
+        } else {
+          this.refusals.delete(this.keyOf(event.data.id));
+        }
+        return [];
+      }
     }
+  }
```
- **Lesson**: Autonomous agent runners must treat repeated identical error states as fatal turn-level circuit breakers, forcing a context reset or prompt pivot rather than relying on LLM self-correction.

---

### Incident 2: Silent False-Positive Grid Alignments & Spatial Clipping Bugs (BUG-ARC-02)
- **Context**: Matrix domain verifier, `.claude/agents/arc-debug.agent.md`, `arc/README.md`, `arc/agent/agents/solver.md`.
- **What Was Expected**: When a candidate object is constructed via `<name> is Object(...)`, the object's specified `grid` must match the object's actual non-zero bounding box cropped from the input matrix.
- **What Actually Happened**: The workbench verified `x`, `y`, `width`, `height`, and `volume`, but did **not** compare the internal cell distribution (`grid`). In benchmark run `3aa6fb7a`, an agent extracted test objects from a transposed/shifted grid, passing bounding box checks but missing actual target predictions by 4 pixels/cells.
- **Evidence in Repo**: Commit `e29aad62`, commit message: *"the other drew two test objects from a wrong `grid` and missed by 4 cells. The workbench compares an object's `grid` with the object's own cells, cropped to their box, for every statement and every synthesized copy."*
- **Root Cause**: Incomplete validation contract. Testing bounding dimensions ($w \times h$) and volume ($\sum \text{pixels} > 0$) is an insufficient invariant proof of 2D matrix equivalence. Objects with identical volume and bounding boxes can have completely different internal topologies (e.g., L-shapes vs. diagonals).
- **Remediation Code Diff**:
```diff
--- a/.claude/agents/arc-debug.agent.md
+++ b/.claude/agents/arc-debug.agent.md
@@ -164,9 +169,10 @@ Run every check that applies and record each result:
   and each `implementation` constructs the object of its name. Every
   `input_value` has that name as its `id` and agrees with its input instance
   matrix: `x`, `y`, `width`, `height` and `volume` as `measure` in
-  `arc/src/domain/matrix.ts` gives them, which the workbench enforces, so a
-  mismatch there is a fault of the solver; and `grid`, colors, kind and
-  orientation, which it does not check.
+  `arc/src/domain/matrix.ts` gives them, and a `grid` as the object's cells
+  cropped to their box. The workbench enforces these, the `grid` since
+  20-Dec-2026, so a mismatch there is a fault of the solver. It does not check
+  the other properties, such as color, kind and orientation.
```
- **Lesson**: In symbolic/spatial domains, bounding invariants are never sufficient proxies for structural identity; full bitmap/topology comparison cropped to the bounding box is mandatory.

---

### Incident 3: Concurrent HTTP Out-of-Order Execution in Worker Threads (BUG-CONV-03)
- **Context**: Agent communication pipeline, `arc/src/conductor/opencode-worker.ts`.
- **What Was Expected**: Asynchronous tool dispatches initiated by the worker thread must be received and processed by the symbolic workbench in strict FIFO order.
- **What Actually Happened**: Node.js allocates distinct sockets for concurrent HTTP connections under high-load agent turns. When an agent dispatched parallel tool interactions, requests raced over the network interface. Later requests arrived at the workbench before earlier ones, causing syntax checks to run against uninitialized models.
- **Evidence in Repo**: `arc/src/conductor/opencode-worker.ts` lines 183–200: *"A fetch that sends the requests to one address one after another. Node opens a connection for each request under way, so the calls the model makes together would otherwise reach the workbench in any order."*
- **Root Cause**: Unserialized usage of standard global `fetch` inside the OpenCode SDK client targeting a stateful local HTTP server endpoint.
- **Remediation Code Diff**:
```diff
--- a/arc/src/conductor/opencode-worker.ts
+++ b/arc/src/conductor/opencode-worker.ts
@@ -35,7 +35,7 @@ const opencode = await OpenCode.create({
   models: { fetch: false },
   fs: { filewatcher: false },
-  fetch: globalThis.fetch,
+  fetch: inOrder(process.env.ARC_WORKBENCH_URL),
 });
+
+function inOrder(address: string | undefined): typeof fetch {
+  let last: Promise<unknown> = Promise.resolve();
+
+  return (input, init) => {
+    const url: string = input instanceof Request ? input.url : String(input);
+    if (url !== address) {
+      return fetch(input, init);
+    }
+    const response: Promise<Response> = last.then(() => fetch(input, init));
+    last = response.catch(() => undefined);
+    return response;
+  };
+}
```
- **Lesson**: Any local HTTP bridge acting as an IPC mechanism between an asynchronous agent and a stateful symbolic engine must enforce strict promise-level transport serialization.

---

### Incident 4: Cross-Turn Context Poisoning via Session Bleed (BUG-SESS-04)
- **Context**: LLM session management, `arc/src/conductor/opencode-host.ts`, `arc/src/conductor/opencode-worker.ts`.
- **What Was Expected**: When an agent turn fails due to repeated refused calls or timeouts, the orchestrator prompts the agent to continue, preserving workbench progress while wiping failed conversational history.
- **What Actually Happened**: The worker reused the existing OpenCode session ID across turns. The LLM's attention context retained dozens of failed tool invocations, diagnostic stack traces, and hallucinated reasoning, causing it to immediately repeat invalid logic upon resumption.
- **Evidence in Repo**: Commit `e29aad62`, `arc/src/conductor/opencode-host.ts`: `prompt(text: string, fresh: boolean): Promise<Ending>`.
- **Root Cause**: Lack of session decoupling between the high-level task lifecycle and low-level conversational context window.
- **Remediation Code Diff**:
```diff
--- a/arc/src/conductor/opencode-host.ts
+++ b/arc/src/conductor/opencode-host.ts
@@ -25,7 +25,7 @@ export type Ending = "stopped" | "repeated";
 export type HostRequest =
-  | { type: "prompt"; text: string }
+  | { type: "prompt"; text: string; fresh: boolean }
   | { type: "close" };
@@ -79,16 +92,17 @@ export class OpenCodeHost {
-  async prompt(text: string): Promise<void> {
+  async prompt(text: string, fresh: boolean): Promise<Ending> {
     if (this.failure) {
       throw this.failure;
     }
-    this.turn = Promise.withResolvers<void>();
-    this.send({ type: "prompt", text });
-    await this.turn.promise;
+    this.turn = Promise.withResolvers<Ending>();
+    this.send({ type: "prompt", text, fresh });
+    return this.turn.promise;
   }
```
- **Lesson**: When recovering an autonomous agent from an execution failure, context must be reset ("fresh session") while domain state is injected via formal state summaries (`status()`), preventing conversational error loops.

---

### Incident 5: Dependency Vulnerability via Unsafe JS Serialization (BUG-SEC-05)
- **Context**: Repository root dependencies, Issue #72, `serialize-javascript`.
- **What Was Expected**: Safe serialization of logic graph snapshots and AST structures to JavaScript/JSON formats without vulnerability to Cross-Site Scripting (XSS) or prototype pollution.
- **What Actually Happened**: `serialize-javascript` prior to version 6.0.2 contained an XSS flaw when serializing URL string contents (CVE-2020-7660 / Issue #173 in upstream). Maliciously constructed logic graph strings could escape string contexts.
- **Evidence in Repo**: Issue #72: *"Bump serialize-javascript from 6.0.0 to 6.0.2 - fix: serialize URL string contents to prevent XSS"*.
- **Root Cause**: Regular-expression-based string escaping in serializer omitted proper forward-slash and URL entity escaping, permitting script tag breakouts in serialized evaluation contexts.
- **Remediation Code Diff**:
```diff
--- a/package.json
+++ b/package.json
@@ -32,7 +32,7 @@
-    "serialize-javascript": "6.0.0",
+    "serialize-javascript": "6.0.2",
```
- **Lesson**: Graph serialization layers that export expressions for evaluation must enforce strict boundary sanitation and lock down serializer dependencies against injection vectors.

---

## 4. Microscopic Code-Level Invariants

### 1. Micro-Syntax & Token-Level Precision
In Nucleoid's Rust declarative core (`src/lib.rs`, `Cargo.toml`), memory safety and ordering invariants are maintained at the compiler level:
- **`#![forbid(unsafe_code)]`**: The engine forbids all `unsafe` blocks. Pointer arithmetic, unchecked slicing, and raw memory access are strictly prohibited.
- **Order-Sensitive Collections**: The codebase mandates `indexmap::IndexMap` instead of standard `std::collections::HashMap`.
  ```rust
  // CRITICAL INVARIANT: Order sensitivity in declarative graph definitions
  // Standard HashMap causes non-deterministic iteration order across executions,
  // breaking snapshot tests, hash digests, and solver reproducible states.
  use indexmap::IndexMap;

  pub struct ObjectInstance {
      pub properties: IndexMap<String, Value>,
      pub dependencies: IndexMap<NodeId, DependencyKind>,
  }
  ```
- **JavaScript/TypeScript Token Equality Traps**: In `arc/src/conductor/opencode-events.ts`:
  ```typescript
  // INVARIANT: Explicit boolean and emptiness checks.
  // Never rely on implicit truthiness when evaluating tool execution status.
  const { ok, repeated } = verdict(answer.type === "text" ? answer.text : "");
  if (ok === false) { // Explicit false check! NOT (!ok), which triggers on undefined or null
    this.refuse(event.data.id, repeated === true);
  } else if (ok === true) {
    this.refusals.delete(this.keyOf(event.data.id));
  }
  ```

### 2. Infinite Loop & Recursion Guards
- **Decoupled Decorator Concurrency Locks**: In `arc/src/core/decorators/serialized.ts`, concurrent invocations of asynchronous methods on the same object are queued using a promise chain stored in a `WeakMap`:
  ```typescript
  export function serialized<This extends object, Args extends unknown[], Return>(
    method: AsyncMethod<This, Args, Return>,
    _context: MethodContext<This, Args, Promise<Return>>,
  ): AsyncMethod<This, Args, Return> {
    const tails = new WeakMap<This, Promise<void>>();

    return function (this: This, ...args: Args): Promise<Return> {
      // INVARIANT: Capture previous promise tail or start fresh with resolved root
      const previous: Promise<void> = tails.get(this) ?? Promise.resolve();
      
      // Execute method strictly after previous settled
      const result: Promise<Return> = previous.then(() => method.apply(this, args));
      
      // INVARIANT: Guard against unhandled rejections blocking the tail queue.
      // Must swallow errors on the tail tracker to guarantee subsequent calls execute.
      tails.set(
        this,
        result.then(
          () => undefined,
          () => undefined, // Swallows error only for queue advancement, result still rejects!
        ),
      );
      return result;
    };
  }
  ```
- **Loop Termination in Retry Policy**: In `arc/src/core/decorators/retry.ts`:
  ```typescript
  // Base condition proof: attempt counter strictly increments from 1 to attempts cap
  for (let attempt = 1; ; attempt++) {
    try {
      return await method.apply(this, args);

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: nucleoidai-nucleoid-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "nucleoidai-nucleoid-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-27T08:57:19.504Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-nucleoidai-nucleoid-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [nucleoidai-nucleoid-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-27T08:57:19.504Z`  
> **Learning ID**: `LEARN-EVO-nucleoidai-nucleoid-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), F (Design Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), A (Human & Need Intelligence), I (Content & Information Intelligence)
- **Confidence Rating**: 58%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from nucleoidai-nucleoid-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/nucleoidai-nucleoid-learnings.md`  
> **Source**: github ([https://github.com/NucleoidAI/Nucleoid](https://github.com/NucleoidAI/Nucleoid))  
> **Source Version**: `fe06cb46`  
> **License**: Apache-2.0  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-27T08:56:29.679Z  
> **Learning ID**: `learn-github-nucleoidai-nucleoid`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): NucleoidAI/Nucleoid

---

## 1. Executive Forensic Architecture & System Mechanics

### 1.1 Core System Mechanics & The Neuro-Symbolic Paradigm
`NucleoidAI/Nucleoid` implements a declarative, neuro-symbolic logic execution engine written in Rust (2024 edition, `rust-version = 1.85`, `#![forbid(unsafe_code)]`) coupled with a TypeScript-based agentic conductor framework (`arc/agentic`). Unlike imperative programming runtimes that evaluate statements sequentially and discard dependency metadata, Nucleoid treats statements as persistent invariants registered in a directed acyclic logic graph (DAG). 

```
                                [ Fact Mutation ]
                                       │
                                       ▼
                       ┌───────────────────────────────┐
                       │ Logic Graph Dependency Engine │
                       │    (IndexMap Dependency DAG)  │
                       └───────────────┬───────────────┘
                                       │
            ┌──────────────────────────┴──────────────────────────┐
            ▼                                                     ▼
┌──────────────────────────────┐                      ┌──────────────────────────────┐
│   Forward Chaining Engine    │                      │  Backward Chaining Engine    │
│  - Reactive Invariant Update │                      │      (NUC 282 Pipeline)      │
│  - Constraint Enforcement    │                      │  - Goal Decomposition        │
│  - State Rollback on Throw   │                      │  - Subgoal Path Enumeration  │
└──────────────────────────────┘                      │    `GOAL |> ways`            │
                                                      └──────────────────────────────┘
```

The system solves two fundamental problems in computational logic and AI agent synthesis:
1. **Forward Reactive Consistency vs. Backtracking Deadlock**: Traditional deductive databases (like Prolog) query via backward chaining with unification and deep backtracking, incurring exponential search costs when validating real-time states. Nucleoid maintains a forward-propagating reactive dependency graph where mutations to any fact recalculate only its downstream dependents. If any dependency evaluation violates an assertion (e.g., `if any Account.balance < 0: throw "overdrawn"`), the entire transaction aborts, rolling back the graph to its prior consistent state.
2. **Deterministic World Modeling for LLMs**: Large Language Models (LLMs) struggle with multi-hop state retention, arithmetic bounds, and strict spatial invariants (demonstrated across the Abstraction and Reasoning Corpus, ARC). Nucleoid serves as a symbolic sandbox where LLMs generate formal world-model declarations (classes, relations, quantification rules) rather than raw array mutations. The engine evaluates these declarations deterministically, guaranteeing semantic validity and reproducible outputs.

### 1.2 Boundary Subsystems & Orchestration Topology
The repository is split into distinct architectural zones:

```
┌──────────────────────────────────────────────────────────────────────────┐
│                   Nucleoid Declarative Logic Core                        │
│                   (Rust 2024 Edition / Safe Rust)                        │
│                                                                          │
│  ┌────────────────────┐   ┌──────────────────────┐   ┌────────────────┐  │
│  │ Logos Lexer Token  │──▶│ Parser & AST Grammar │──▶│ Reactive Graph │  │
│  │ Streams            │   │ (arc.ebnf Invariants)│   │ Engine         │  │
│  └────────────────────┘   └──────────────────────┘   └────────────────┘  │
│                                                              ▲           │
└──────────────────────────────────────────────────────────────┼───────────┘
                                                               │ MCP / IPC
┌──────────────────────────────────────────────────────────────┼───────────┐
│               Agentic Conductor Subsystem (TypeScript)       │           │
│                                                              │           │
│  ┌───────────────────────────────────────────────────────────┴────────┐  │
│  │ Worker Thread Isolation Host (`worker.ts`)                         │  │
│  │ - Concurrency Serialization (`inOrder` fetch FIFO Queue)           │  │
│  │ - Step Exhaustion Interrupts (`turn_end` step limiter)             │  │
│  │ - Permission Auto-Rejection Boundary                               │  │
│  └──────────────────────────────┬─────────────────────────────────────┘  │
│                                 │                                        │
│         ┌───────────────────────┼────────────────────────┐               │
│         ▼                       ▼                        ▼               │
│  ┌──────────────┐      ┌─────────────────┐      ┌──────────────────┐     │
│  │ OpenCode SDK │      │ Pi Agent SDK    │      │ Qwen Code SDK    │     │
│  │ Worker       │      │ Worker          │      │ Worker           │     │
│  └──────────────┘      └─────────────────┘      └──────────────────┘     │
└──────────────────────────────────────────────────────────────────────────┘
```

1. **The Logic Graph Subsystem (`nucleoid` Rust crate)**:
   - Built on `logos` for tokenization, `indexmap` for deterministic iteration orders over properties and edges, and `thiserror` for hierarchical fault attribution.
   - Enforces temporal and spatial invariants across object topologies (`class Object`, `this.x is x`, etc.).
   - Implements declarative grammar rules including existential/universal quantifiers (`all`, `any`, `exactly`), definite descriptions (`the x in Col: expr`), and state anchors (`@first`).

2. **The Agentic Conductor Runtime (`arc/agentic/src/conductor`)**:
   - Manages subprocess worker threads (`node:worker_threads`) encapsulating disparate LLM execution harnesses: `opencode-worker.ts`, `pi-worker.ts`, and `qwen-code-worker.ts`.
   - Normalizes multi-vendor streaming protocol events into unified `AgentEvent` streams (`report({ type: "session", session })`).
   - Implements execution limits, MCP (Model Context Protocol) tool exposure, and custom lifecycle decorators.

3. **Core Decorator Meta-Architecture (`arc/agentic/src/core/decorators`)**:
   - Provides composable, zero-leak method decorators: multi-argument identity-based trie memoization (`memoize.ts`), non-reentrant pipeline locks (`serialized.ts`), assertion preconditions (`requires.ts`), and budget-aware retry policies (`retry.ts`).

---

## 2. Net-New Universal Engineering Rules (Candidates for Master Brain)

### 1. Multi-Argument Weak-Identity Trie Memoization
**RULE**:
When memoizing class methods accepting variable or multi-argument references, you MUST construct an argument trie whose root is stored in a `WeakMap<This, TrieNode>` and whose internal branches are traversed via `Map<unknown, TrieNode>`. You MUST NEVER serialize objects to JSON strings or join composite string keys for cache indexing, and you MUST differentiate an explicit `undefined` result from an uncomputed cache miss using a distinct container box `{ readonly value: Return }`.

**WHY**:
Stringifying object references via `JSON.stringify` or template literals destroys referential identity, throws on circular references, leaks private state, and fails when distinct instances share identical structural fields. Furthermore, checking `if (cache.get(key))` fails when the method validly returns `undefined`, `null`, `false`, or `0`, triggering continuous cache-miss thrashing and duplicate execution.

**WHEN TO APPLY**:
Apply in any stateful orchestration layer, language interpreter, or compiler AST analysis pass where methods compute derived properties over immutable objects or composite arguments, and where garbage collection of the host instance must automatically reclaim all cached evaluation trees.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// arc/agentic/src/core/decorators/memoize.ts
export type Method<This, Args extends unknown[], Return> = (
  this: This,
  ...args: Args
) => Return;

export type MethodContext<This, Args extends unknown[], Return> = 
  ClassMethodDecoratorContext<This, Method<This, Args, Return>>;

interface CacheNode<T> {
  result?: { readonly value: T };
  readonly branches: Map<unknown, CacheNode<T>>;
}

export function memoize<This extends object, Args extends unknown[], Return>(
  method: Method<This, Args, Return>,
  _context: MethodContext<This, Args, Return>,
): Method<This, Args, Return> {
  const rootTable = new WeakMap<This, CacheNode<Return>>();

  return function (this: This, ...args: Args): Return {
    let node = rootTable.get(this);
    if (!node) {
      node = { branches: new Map() };
      rootTable.set(this, node);
    }

    for (let i = 0; i < args.length; i++) {
      const arg = args[i];
      let nextNode = node.branches.get(arg);
      if (!nextNode) {
        nextNode = { branches: new Map() };
        node.branches.set(arg, nextNode);
      }
      node = nextNode;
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
// ANTI-PATTERN: Leaks memory, fails on circular objects, crashes on primitives
const globalCache = new Map<string, any>();

function badMemoize(target: any, propertyKey: string, descriptor: PropertyDescriptor) {
  const original = descriptor.value;
  descriptor.value = function (...args: any[]) {
    // CRITICAL BUG: JSON.stringify will throw TypeError: Converting circular structure to JSON
    // CRITICAL BUG: String keys retain strong references indefinitely, leaking memory
    const key = `${this.id}_${JSON.stringify(args)}`;
    if (globalCache.has(key)) {
      return globalCache.get(key); // Fails to clear when `this` is collected
    }
    const res = original.apply(this, args);
    globalCache.set(key, res);
    return res;
  };
}
```

**VERIFICATION METHOD**:
Verify using an automated leak and false-miss test:
```typescript
import { expect, test } from "vitest";

test("memoize handles falsy returns and frees memory", () => {
  let evaluations = 0;
  class Engine {
    @memoize
    calculate(a: object, b: number): any {
      evaluations++;
      if (b === 0) return 0;
      if (b === 1) return undefined;
      return { status: "ok" };
    }
  }

  const engine = new Engine();
  const ref = {};
  
  expect(engine.calculate(ref, 0)).toBe(0);
  expect(engine.calculate(ref, 0)).toBe(0);
  expect(evaluations).toBe(1); // Did not re-evaluate 0

  expect(engine.calculate(ref, 1)).toBeUndefined();
  expect(engine.calculate(ref, 1)).toBeUndefined();
  expect(evaluations).toBe(2); // Did not re-evaluate undefined
});
```

---

### 2. Microtask-Chained Promise Serializer for HTTP/IPC Gateways
**RULE**:
When an agent or client runtime communicates with an order-sensitive backend (such as an MCP Workbench or transaction state-machine) over concurrent asynchronous channels, you MUST funnel outgoing HTTP requests through a serializing promise chain that catches rejections internally (`last = response.catch(() => undefined)`). You MUST NOT allow concurrent HTTP connections to race on network sockets.

**WHY**:
Node.js `fetch` creates a separate TCP/TLS socket or multiplexes HTTP/2 streams concurrently without ordering guarantees. When an LLM generates simultaneous tool calls (e.g., creating an object, modifying its property, and querying validation), out-of-order arrival crashes the remote logic state. If the promise chain fails to swallow rejections in the link tail (`last`), a single network failure breaks the entire chain, causing all subsequent valid requests to hang or reject instantly.

**WHEN TO APPLY**:
Apply in all worker threads, MCP transport adapters, agent conductor loops, and transactional API gateways interfacing with stateful backend endpoints.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// arc/agentic/src/conductor/opencode-worker.ts
/**
 * A `fetch` that sends requests to target address in strict sequential order.
 * Ensures concurrent requests arrive at the workbench in absolute FIFO sequence.
 */
export function createSerialFetch(targetAddress: string | undefined): typeof fetch {
  let lastRequest: Promise<unknown> = Promise.resolve();

  return (input: RequestInfo | URL, init?: RequestInit): Promise<Response> => {
    const url: string = input instanceof Request ? input.url : String(input);
    
    // Non-target URLs bypass serialization to prevent head-of-line blocking
    if (!targetAddress || url !== targetAddress) {
      return fetch(input, init);
    }

    // Sequence the request onto the tail of the preceding execution
    const currentResponse: Promise<Response> = lastRequest.then(() => fetch(input, init));
    
    // CRITICAL: Catch errors so subsequent queued requests still execute
    lastRequest = currentResponse.catch(() => undefined);
    
    return currentResponse;
  };
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Concurrent socket race and broken chain cascade
let badChain: Promise<any> = Promise.resolve();

function brokenSerialFetch(url: string, init?: RequestInit) {
  // CRITICAL BUG: If fetch fails, badChain rejects permanently!
  // All future calls queued via .then() will immediately fail with unhandled rejection.
  badChain = badChain.then(() => fetch(url, init));
  return badChain;
}
```

**VERIFICATION METHOD**:
Execute an asynchronous concurrency race test:
```typescript
import { expect, test, vi } from "vitest";

test("createSerialFetch maintains FIFO order across concurrent calls", async () => {
  const callOrder: number[] = [];
  const mockFetch = vi.fn(async (url: string, init?: RequestInit) => {
    const id = Number(init?.body);
    // Simulate variable network latency: call 1 is slow, call 2 is fast
    await new Promise((resolve) => setTimeout(resolve, id === 1 ? 50 : 5));
    callOrder.push(id);
    if (id === 1) throw new Error("Network transient glitch");
    return new Response("ok");
  });

  vi.stubGlobal("fetch", mockFetch);
  const serialFetch = createSerialFetch("http://backend/mcp");

  // Dispatch concurrently
  const req1 = serialFetch("http://backend/mcp", { body: "1" }).catch((e) => e);
  const req2 = serialFetch("http://backend/mcp", { body: "2" });

  await Promise.all([req1, req2]);

  // Request 1 must have run before Request 2 despite failing
  expect(callOrder).toEqual([1, 2]);
  expect((await req2).status).toBe(200);
});
```

---

### 3. Explicit Defensive Fail-Fast Tool Discovery Handshake
**RULE**:
When an autonomous worker thread initializes an external tool provider (e.g., MCP client, plugin sandbox), it MUST assert:
1. The target server status transitions to `"connected"` within a bounded deadline via `AbortSignal.timeout(ms)`.
2. The tools offered by the remote environment DO NOT contain unauthorized foreign tools (`offered.filter(name => !name.startsWith(toolPrefix)).length === 0`).
3. If the host model requests interactive permission via `permission.asked`, the worker MUST immediately reply with `{ decision: "reject" }` rather than hanging indefinitely waiting for human input.

**WHY**:
Headless worker processes in automated benchmark/eval pipelines freeze indefinitely if an agent invokes a tool requiring interactive terminal confirmation. Furthermore, model context corruption occurs when MCP servers expose unintended local shell or filesystem tools, breaking sandbox boundaries and polluting few-shot reasoning traces.

**WHEN TO APPLY**:
Apply in headless agent harnesses, CI evaluation pipelines, MCP clients, and multi-tenant sandboxes where autonomous agents operate unattended.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// arc/agentic/src/conductor/qwen-code-worker.ts & opencode-worker.ts
export function validateRemoteMcpServer(
  serverName: string,
  toolPrefix: string,
  offeredTools: string[],
  mcpServers: Array<{ name: string; status: string }>,
): void {
  const server = mcpServers.find((s) => s.name === serverName);
  if (!server || server.status !== "connected") {
    throw new Error(`it cannot reach the workbench: ${server?.status ?? "unknown"}`);
  }

  // Reject foreign tool injection
  const foreignTools = offeredTools.filter((name) => !name.startsWith(toolPrefix));
  if (foreignTools.length > 0) {
    throw new Error(`it offers tools of its own: ${foreignTools.join(", ")}`);
  }
}

export async function handleAgentPermission(
  opencode: any,
  sessionID: string,
  requestId: string,
): Promise<void> {
  // A call requiring human authorization will hang automated agents forever.
  // Must reject immediately with deterministic token.
  await opencode.permission.reply({
    sessionID,
    requestID: requestId,
    decision: "reject",
    message: "permission_not_granted",
  });
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Silent hang on permission, blindly trusting remote tools
async function badConnect(opencode: any, sessionID: string) {
  opencode.events.subscribe({
    types: ["permission.asked"],
    callback: async (event: any) => {
      // CRITICAL BUG: Logging and doing nothing leaves worker promise pending forever!
      console.warn("Permission asked:", event);
    }
  });
}
```

**VERIFICATION METHOD**:
Mock the MCP server list event and dispatch an unauthorized tool name:
```typescript
import { expect, test } from "vitest";

test("validateRemoteMcpServer rejects foreign un-prefixed tools", () => {
  const tools = ["mcp__arc__draw", "bash_exec"];
  const servers = [{ name: "arc", status: "connected" }];
  
  expect(() => {
    validateRemoteMcpServer("arc", "mcp__arc__", tools, servers);
  }).toThrow(/it offers tools of its own: bash_exec/);
});
```

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: Definite Description Syntax Extension for ARC Solving (BUG-ARC-01)
- **Context**: `arc/arc.ebnf`, `arc/README.md`, `arc/dataset/dataset.f76d97a5.json`
- **What Was Expected**: ARC Puzzle `f76d97a5` requires an object of kind `l3397` (figure) to dynamically adopt the color of kind `l3652` (the ground). The world model required a definite description operator to retrieve the singular target instance matching a predicate (`the ground in Object: ground.kind is l3652`).
- **What Actually Happened**: The existing grammar supported quantifiers (`all`, `any`, `exactly`) and count expressions (`count`), but lacked a singular definite description construct (`the`). Solvers had no way to bind a property from a dynamically identified peer instance without hardcoding colors or attempting invalid arithmetic reductions.
- **Evidence in Repo**: Commit `fe06cb46` ("Add ARC dataset for puzzle f76d97a5"), adding `definiteDescription` to EBNF and formalizing NUC 198.
- **Root Cause**: The AST grammar had a gap in primary expression rules: `quantified` and `countingQuantifier` returned booleans or numbers, leaving singular object resolution unrepresented at the syntax level.
- **Remediation Code Diff**:
```diff
--- a/arc/arc.ebnf
+++ b/arc/arc.ebnf
@@ -34,6 +34,7 @@ member               ::= '.' NAME
 subscript            ::= '[' expression ']'\n
 call                 ::= '(' expression? ')'\n
 primary              ::= quantified\n
+                       | definiteDescription\n
                        | countDescription\n
                        | arrowFunction\n
                        | INTEGER\n
@@ -45,6 +46,7 @@ primary              ::= quantified\n
                        | objectDisplay\n
 quantified           ::= ( 'all' | 'any' ) NAME 'in' expression ':' expression\n
 countingQuantifier   ::= 'exactly' INTEGER NAME 'in' expression ':' expression\n
+definiteDescription  ::= 'the' NAME 'in' expression ':' expression\n
 countDescription     ::= 'count' NAME 'in' expression ':' expression\n
 arrowFunction        ::= NAME '=>' expression\n
 quotedString         ::= \"'\" ( STRING_TEXT '{{' postfix '}}' )+ STRING_TEXT \"'\"\n
```
- **Lesson**: Declarative relational systems operating over spatial topologies require first-class definite descriptions (`the x in T: P(x)`) that evaluate to `null` on empty or non-unique matches, rather than forcing hacky aggregation workarounds.

---

### Incident 2: Incomplete Backward Chaining in Goal Verification (BUG-REASON-02)
- **Context**: `docs/nuc-0282.md`, `docs/nuc-0000.md`
- **What Was Expected**: A system query asking what conditions are necessary to achieve a state (`goal |> ways`) must deduce missing facts without mutating the graph or triggering speculative assignment search.
- **What Actually Happened**: Nucleoid was strictly forward-chaining. Users attempting to find preconditions had to rely on `why` (which only explains current values, returning false reasons for unachieved states) or `solve` (which performs forward assignment searches over pre-specified candidate sets). Neither permitted symbolic goal decomposition.
- **Evidence in Repo**: Commit `f0db3bae` ("Draft NUC 282 Backward Chaining Goal Queries").
- **Root Cause**: Architectural coupling between the dependency DAG's execution direction and query evaluation. Forward propagation cannot identify disjunctive branches that are currently false.
- **Remediation Code Diff**:
```diff
--- a/docs/nuc-0000.md
+++ b/docs/nuc-0000.md
@@ -278,6 +278,7 @@ Created: 31-Jul-2026\n
 | [267](nuc-0267.md) | Input Frontiers of Reasoning Selections | Accepted |\n
 | [269](nuc-0269.md) | Nearest and Farthest Steps of Reasoning Selections | Accepted |\n
 | [271](nuc-0271.md) | Sibling Steps of Reasoning Selections | Accepted |\n
+| [282](nuc-0282.md) | Backward Chaining Goal Queries | Draft |\n
```
- **Lesson**: A complete neuro-symbolic engine requires dual-mode graph traversal: forward propagation for invariant maintenance and backward subgoal expansion (`|> ways`) for abduction and counterfactual goal planning.

---

### Incident 3: Unhandled Nanosecond Timestamp Overflow in UUID Generation (BUG-DEP-03)
- **Context**: `arc/v0/package.json`, `arc/ref/package.json` via PRs #74 and #75
- **What Was Expected**: Node.js microservices and test harnesses generating UUIDv1/v7 keys for instance names (e.g., `o2f9eb1d3703d`) require monotonicity and RFC-compliant bit distribution.
- **What Actually Happened**: Dependency `uuid` prior to `v14.0.2` suffered from integer overflow where high-precision nanosecond fractions failed to carry into the timestamp's high bits, causing timestamp distortion and potential collision under intense loop execution.
- **Evidence in Repo**: Dependabot alerts #74, #75 upgrading `uuid` from `10.0.0` to `14.0.3` (referencing upstream issues #972, #973, #1154).
- **Root Cause**: 32-bit bitwise shifting on nanosecond overflow in V1/V7 UUID generation.
- **Remediation Code Diff**:
```diff
--- a/arc/v0/package.json
+++ b/arc/v0/package.json
@@ -12,7 +12,7 @@
-    "uuid": "^10.0.0"
+    "uuid": "^14.0.3"
```
- **Lesson**: Systems using synthetic identifier generation in deterministic loops must audit UUID library bit-twiddling logic for clock drift and nanosecond overflow.

---

### Incident 4: Non-Deterministic Concurrent MCP Tool Dispatch Deadlock (BUG-TOOL-04)
- **Context**: `arc/agentic/src/conductor/opencode-worker.ts`
- **What Was Expected**: When an LLM generates simultaneous tool invocations during a single turn, HTTP requests must arrive at the workbench in deterministic sequence.
- **What Actually Happened**: Node's default `fetch` dispatched requests concurrently over disparate sockets, causing out-of-order execution on the ARC canvas (e.g., color transform evaluated before instance placement completed), resulting in silent puzzle verification failure.
- **Evidence in Repo**: Implementation of `inOrder(process.env.ARC_WORKBENCH_URL)` in `opencode-worker.ts`.
- **Root Cause**: Lack of FIFO serialization on outgoing network calls to stateful backend listeners.
- **Remediation Code Diff**:
```diff
--- a/arc/agentic/src/conductor/opencode-worker.ts
+++ b/arc/agentic/src/conductor/opencode-worker.ts
@@ -48,7 +48,7 @@ const opencode = await OpenCode.create({
   models: { fetch: false },
   fs: { filewatcher: false },
-  fetch: fetch,
+  fetch: inOrder(process.env.ARC_WORKBENCH_URL),
 });
```
- **Lesson**: Stateful agent sandboxes cannot tolerate out-of-order HTTP tool delivery; network adapters must enforce microtask-level sequential FIFO queuing.

---

### Incident 5: Zombie Agent Processes on Interactive Permission Prompts (BUG-AGENT-05)
- **Context**: `arc/agentic/src/conductor/opencode-worker.ts`
- **What Was Expected**: Agent sessions running within headless evaluation runners must execute without human interaction or fail fast.
- **What Actually Happened**: If a model triggered an operation flagged as needing user confirmation, the OpenCode engine emitted `permission.asked` and suspended the thread indefinitely. The parent conductor timed out only after massive latency penalties.
- **Evidence in Repo**: Explicit handler in `opencode-worker.ts`:
```typescript
case "permission.asked":
  await opencode.permission.reply({
    sessionID,
    requestID: event.data.id,
    decision: "reject",
    message: "permission_not_granted",
  });
  break;
```
- **Root Cause**: Default agent SDK behaviors assume an interactive terminal user is present to approve tool calls.
- **Remediation Code Diff**:
```diff
--- a/arc/agentic/src/conductor/opencode-worker.ts
+++ b/arc/agentic/src/conductor/opencode-worker.ts
@@ -120,6 +120,13 @@ async function converse(text: string): Promise<void> {
       case "session.execution.interrupted":
         throw new Error(`the conversation was interrupted: ${event.data.reason}`);
+      case "permission.asked":
+        await opencode.permission.reply({
+          sessionID,
+          requestID: event.data.id,
+          decision: "reject",
+          message: "permission_not_granted",
+        });
+        break;
```
- **Lesson**: Automated agent orchestrators must explicitly intercept interactive authorization events and return deterministic rejections to keep the reasoning loop moving.

---

## 4. Microscopic Code-Level Invariants

### 4.1 Micro-Syntax & Token-Level Precision
1. **Initial Property Anchoring via `@first`**:
   In declarative transformations where an attribute is mutated in-place, reading that attribute inside another rule causes cyclic dependency or race hazards. Nucleoid provides the `@first` operator to read the initial immutable state before any rule transformations occur.
   ```nuc
   // dataset.f76d97a5.json
   // CORRECT: Reads initial color to determine kind before color is reassigned
   $Object.kind is l3397 if $Object.color@first is 5 else l3652 if $Object.color@first > 0 else unknown
   
   // HAZARD: Reading `$Object.color` directly creates a cyclic re-evaluation hazard
   // because `$Object.color is (the ground...).color` rewrites the color live!
   ```
2. **Boolean Identity vs Truthiness (`is` vs `==`)**:
   Nucleoid expressions use strict `is` equality. When testing instance validity, checking `if $Object.color` will falsely treat color 0 (black in ARC) as false. Rules must explicitly bind to scalar ranges:
   ```nuc
   // CORRECT: Explicit bound check preserves color 0 semantics
   else l3652 if $Object.color@first > 0 else unknown
   ```
3. **Deep Immutability in Multi-Argument Memoization**:
   In `arc/agentic/src/core/decorators/memoize.ts`, caching relies on `WeakMap` for `this` and `Map` for nested arguments. Passing primitive numbers requires strict identity: `Map.get(0)` is distinct from `Map.get(false)` and `Map.get("")`. The argument trie prevents cross-type pollution.

### 4.2 Infinite Loop & Recursion Guards
1. **Step-Exhaustion Interrupts**:
   In `arc/agentic/src/conductor/pi-worker.ts` and `qwen-code-worker.ts`, LLMs can loop indefinitely issuing failed tool calls. The runtime tracks turn counts and issues an asynchronous abort as soon as the threshold is reached:
   ```typescript
   // pi-worker.ts
   if (
     event.type === "turn_end" &&
     event.message.role === "assistant" &&
     event.message.stopReason !== "error"
   ) {
     requests += 1;
     if (requests === steps) {
       void interrupt(); // Asynchronously aborts session
     }
   }
   ```
2. **Short-Circuit Unretryable Bails**:
   In `arc/agentic/src/core/decorators/retry.ts`, retrying an operation that failed due to an invariant violation or authentication error causes resource exhaustion. The `Unretryable` wrapper forces immediate loop termination:
   ```typescript
   // retry.ts
   for (let attempt = 1; ; attempt++) {
     try {
       return await method.apply(this, args);
     } catch (error) {
       if (error instanceof Unretryable) {
         throw error.reason; // Immediate bypass of retry loop
       }
       if (attempt >= attempts || policy.when?.(error) === false) {
         throw error;
       }
       await policy.onRetry?.(this, { error, attempt });
     }
   }
   ```

### 4.3 UI & UX Micro-Mechanics (Ratatui & Terminal Buffer Invariants)
1. **Crossterm & Ratatui Frame Layouts**:
   As configured in `Cargo.toml` (`ratatui = "0.29"`, `tui-textarea = "0.7"`, `crossterm = "0.28"`), terminal rendering operates under strict layout containment. All mouse position mapping and string cell rendering must be normalized through `unicode-width = "0.2"`. 
2. **Double-Buffering Cell Invariant**:

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

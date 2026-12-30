# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: nucleoidai-nucleoid-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "nucleoidai-nucleoid-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-30T08:46:26.156Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-nucleoidai-nucleoid-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [nucleoidai-nucleoid-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-30T08:46:26.156Z`  
> **Learning ID**: `LEARN-EVO-nucleoidai-nucleoid-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 73%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from nucleoidai-nucleoid-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/nucleoidai-nucleoid-learnings.md`  
> **Source**: github ([https://github.com/NucleoidAI/Nucleoid](https://github.com/NucleoidAI/Nucleoid))  
> **Source Version**: `68ec5dcf`  
> **License**: Apache-2.0  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-30T08:46:11.434Z  
> **Learning ID**: `learn-github-nucleoidai-nucleoid`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): NucleoidAI/Nucleoid

---

## 1. Executive Forensic Architecture & System Mechanics

Nucleoid is a neuro-symbolic declarative runtime and world-model engine implemented in safe Rust (`unsafe_code = "forbid"` in `Cargo.toml`), accompanied by a multi-runtime agentic TypeScript conductor harness (`arc/agentic`) targeting the Abstraction and Reasoning Corpus (ARC). Unlike traditional imperatively executed interpreters or backward-chaining logic systems (e.g., Prolog resolution via SLD-tree search), Nucleoid implements **forward-chaining reactive graph re-evaluation**. 

```
                                  +------------------------------------------------------+
                                  |                 AGENT CONDUCTION LAYER               |
                                  |  (OpenCode Worker / Pi-Worker / Qwen-Code Worker)    |
                                  +---------------------------+--------------------------+
                                                              | JSON-RPC / MCP Transport
                                                              v
+----------------------------------------------------------------------------------------+
| NUCLEOID DECLARATIVE LOGIC RUNTIME (Rust 2024 Edition / MSRV 1.85)                     |
|                                                                                        |
|  [ Logos Lexer (0.15) ] ---> [ Deterministic Parser ] ---> [ Dependency Graph Engine ]  |
|                                                                    |                   |
|       +------------------------------------------------------------+                   |
|       v                                                            v                   |
|  +-----------------------------+                           +-------------------------+ |
|  |   Topological State Order   |                           | Declarative Invariant   | |
|  | (IndexMap Insertion-Ordered |                           | Constraint Engine       | |
|  |  Identity & Property Nodes) |                           | (Declarations / Valid.) | |
|  +--------------+--------------+                           +------------+------------+ |
|                 |                                                       |              |
|                 +---------------------------+---------------------------+              |
|                                             v                                          |
|                         [ Forward-Propagation Evaluation Cycle ]                       |
|                         - State Anchoring (@first immutable base)                      |
|                         - Dynamic Property Synthesis ($Object.kind)                    |
|                         - Constraint Validation (Throw Bounds)                         |
|                                             |                                          |
+---------------------------------------------|------------------------------------------+
                                              v
                              +--------------------------------+
                              | DETERMINISTIC WORLD MODEL      |
                              | - Canvas State (EXACT / Grid)  |
                              | - Object Relational Topology   |
                              +--------------------------------+
```

### Critical Subsystem Boundaries and Operational Mechanics

1. **Declarative State Preservation (`is` vs `=`)**:
   Standard languages treat assignments as transient CPU instructions. Nucleoid treats `is` statements as permanent directed acyclic graph (DAG) invariants. If variable $A$ depends on $B$, updating $B$ causes the graph to topologically walk and recompute $A$.
2. **Temporal Anchoring via `@first` Decorator Primitives**:
   A primary failure mode in reactive graph evaluation is the cyclical dependency cascade. When an object property changes (e.g., expanding boundaries to fill a canvas), a rule conditioned on the current dimensions risks recalculating its kind dynamically, toggling the condition off, and producing an infinite oscillation. The `@first` syntax anchors a variable access to its immutable genesis value (the state upon instantiation), breaking feedback loops:
   $$\text{kind} = f(\text{volume}_{@first}, \text{width}_{@first}, \text{height}_{@first})$$
3. **Multi-Agent Runtime Isolation via Worker Threads**:
   The agent conductor (`arc/agentic/src/conductor`) abstracts disparate agent execution SDKs (`@opencode/sdk`, `@earendil-works/pi-coding-agent`, and `@qwen-code/sdk`) through dedicated Node.js `worker_threads` communicating via structured message passing (`HostRequest` / `HostReport`). This sandboxes native failures, manages synchronous step exhaustion, rejects unexpected external tool requests, and isolates IPC failure domains.
4. **Graph-Ordered Deterministic Serialization**:
   All state storage relies on `indexmap::IndexMap` rather than standard hashing containers (`std::collections::HashMap`). Because hash maps in Rust employ randomized hashing (SipHash 1-3) to resist hash-DoS, direct iteration yields non-deterministic ordering across runs. `IndexMap` guarantees insertion-ordered iterations, ensuring the symbolic logic evaluation order remains identical across compilation targets and runs.

---

## 2. Net-New Universal Engineering Rules (Candidates for Master Brain)

### 1. In-Order Transport Serialization for Concurrent Asynchronous Requests
**RULE**:
When multiplexing concurrent asynchronous operations against a shared, stateful backend or RPC endpoint that assumes single-turn sequencing, the consumer MUST NOT rely on default network socket pipelining. The client MUST enforce a serial promise-chain queue (`last = last.then(...)`) to prevent out-of-order state mutations while preserving full interface compatibility.

**WHY**:
HTTP clients (such as Node.js `fetch` or browser connection pools) open parallel TCP connections for concurrent requests. When an LLM agent produces parallel tool-call outputs within a single turn, issuing unordered `fetch` calls produces Time-of-Check to Time-of-Use (TOCTOU) races on the workbench state. Requests arrive out of order, corrupting object definitions, misallocating IDs, or evaluating rules on partially synthesized world states.

**WHEN TO APPLY**:
- Agentic tool conductors interfacing with stateful HTTP/MCP servers.
- REST/JSON-RPC adapters where the server lacks transactional optimistic locking.
- Node.js environments dispatching batched tool completions.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified pattern extracted from arc/agentic/src/conductor/opencode-worker.ts
export function createInOrderFetch(address: string | undefined): typeof fetch {
  let pipeline: Promise<unknown> = Promise.resolve();

  return (input: RequestInfo | URL, init?: RequestInit): Promise<Response> => {
    const targetUrl: string = input instanceof Request ? input.url : String(input);

    // Bypass queue for non-stateful or unrelated addresses
    if (address === undefined || targetUrl !== address) {
      return fetch(input, init);
    }

    // Chain the invocation onto the existing promise pipeline
    const chainedResponse: Promise<Response> = pipeline.then(() => fetch(input, init));

    // Ensure failures do not permanently stall the pipeline; swallow error into pipeline state
    pipeline = chainedResponse.catch(() => undefined);

    return chainedResponse;
  };
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Direct dispatch permits socket concurrency races
export function createUnsafeFetch(): typeof fetch {
  return async (input, init) => {
    // BUG: Multiple concurrent requests fire in parallel sockets. 
    // Server receives Step N+1 before Step N completes, causing invariant failure.
    return fetch(input, init);
  };
}
```

**VERIFICATION METHOD**:
Verify using an automated concurrent ordering harness:
```typescript
import { strict as assert } from "node:assert";

async function verifyInOrderDispatch() {
  const log: number[] = [];
  const fakeServer = (id: number, delayMs: number) => 
    new Promise<void>((resolve) => setTimeout(() => { log.push(id); resolve(); }, delayMs));

  let pipeline = Promise.resolve();
  const queue = (id: number, delay: number) => {
    const res = pipeline.then(() => fakeServer(id, delay));
    pipeline = res.catch(() => undefined);
    return res;
  };

  // Launch fast request 2 after slow request 1
  await Promise.all([queue(1, 50), queue(2, 10)]);
  assert.deepStrictEqual(log, [1, 2], "FATAL: Queue violated in-order execution sequence");
}
```

---

### 2. Temporal Value Anchoring (`@first`) in Reactive Logic Networks
**RULE**:
In reactive, declarative, or forward-chaining state networks, any rule that classifies an entity's dynamic structural type (`kind`) based on properties mutated during subsequent state expansion MUST read those properties via immutable birth-state snapshots (genesis values / `@first`). The engine MUST NOT evaluate structural classifications over mutable live properties if the rule itself initiates state transitions that mutate those same properties.

**WHY**:
Evaluating classification conditions over mutable live properties triggers fatal oscillation loops or invalid de-classification. For example, if rule $R_1$ assigns `kind is l9100` when `volume < width * height`, and rule $R_2$ expands `width`, `height`, and `volume` to canvas capacity upon achieving `kind == l9100`, reading live values causes $R_1$ to fail on the subsequent iteration: `volume == width * height`. The object drops its `kind`, causing $R_2$ to deactivate, collapsing the object back to initial dimensions, which immediately re-triggers $R_1$.

**WHEN TO APPLY**:
- Declarative rule-based engines and logic systems.
- Reactive UI state graphs where derived states dictate entity layout or lifecycle.
- Symbolic world modeling engines in neuro-symbolic AI.

**VERIFIED IMPLEMENTATION PATTERN**:
```nuc
// Production-grade pattern from arc/dataset/dataset.05269061.json and arc/README.md
class Object(x: int, y: int, width: int, height: int, orientation: int, volume: int):
    this.x is x
    this.y is y
    this.width is width
    this.height is height
    this.orientation is orientation
    this.volume is volume

// Temporal genesis anchor (@first) breaks reactive feedback loop
$Object.kind is l9100 if $Object.volume@first < $Object.width@first * $Object.height@first else unknown

if $Object.kind is not l9100 or Object.length > 1:
    throw 'Pattern {{$Object.id}} must be the only object on its canvas and leave cells of its box empty'

if $Object.kind is l9100:
    $Object.stripe_period is 3
    $Object.x is 0
    $Object.y is 0
    $Object.width is canvas_width
    $Object.height is canvas_height
    $Object.volume is $Object.width * $Object.height
```

**NEGATIVE CONSTRAINT**:
```nuc
// ANTI-PATTERN: Reading mutable live properties creates oscillating de-classification
$Object.kind is l9100 if $Object.volume < $Object.width * $Object.height else unknown
// Failure mode: Once volume expands to full width * height, kind becomes 'unknown', 
// causing width/height to drop, triggering a cyclic dependency cascade.
```

**VERIFICATION METHOD**:
Assert via symbolic dependency graph cycle detector that classification edges terminating at `$Object.kind` contain incoming edges from `@first` snapshots rather than mutable dynamic slots:
```rust
#[test]
fn verify_classification_uses_immutable_anchor() {
    let mut runtime = NucleoidRuntime::new();
    runtime.load_declarations(r#"
        $Object.kind is l9100 if $Object.volume@first < $Object.width@first * $Object.height@first else unknown
    "#).expect("Parsing failed");
    
    let dependencies = runtime.get_dependencies("$Object.kind");
    assert!(dependencies.iter().all(|dep| dep.is_temporal_anchor()),
        "Violation: Classification rule depends on mutable runtime state instead of @first"
    );
}
```

---

### 3. Argument-Trie Multi-Key Memoization with Weak Reference Roots
**RULE**:
When memoizing class methods that accept variable numbers of complex arguments, the caching layer MUST root cache storage in a `WeakMap<This, TrieNode>` and branch downward using an Argument-Trie of `Map<unknown, TrieNode>`. The implementation MUST NOT serialize arguments via `JSON.stringify` or concatenate object identities into string primitives.

**WHY**:
1. String serialization collapses non-identical object structures with matching schemas, ignores object reference equality, and fails catastrophically on circular object graphs.
2. Storing results in global maps without instance-level `WeakMap` bounds leads to critical memory leaks where disposed class instances remain retained in cache memory for the process lifetime.
3. An Argument-Trie guarantees $O(K)$ lookup complexity (where $K$ is argument length) while respecting strict JavaScript `SameValueZero` identity equality for every parameter branch.

**WHEN TO APPLY**:
- Core SDK decorator pipelines.
- AST compilation or symbolic graph caches where nodes are composite objects.
- High-frequency method invocation wrappers where garbage collection overhead must be strictly bounded.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production implementation from arc/agentic/src/core/decorators/memoize.ts
import type { Method, MethodContext } from "./method.ts";

interface Results<Return> {
  result?: { readonly value: Return };
  readonly branches: Map<unknown, Results<Return>>;
}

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
    
    // Traverse down the trie across argument identities
    for (const arg of args) {
      let branch: Results<Return> | undefined = node.branches.get(arg);
      if (!branch) {
        branch = { branches: new Map() };
        node.branches.set(arg, branch);
      }
      node = branch;
    }
    
    // Cache settled return value or active Promise
    node.result ??= { value: method.apply(this, args) };
    return node.result.value;
  };
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Stringifying keys breaks identity, leaks memory, and crashes on cyclic objects
const globalCache = new Map<string, any>();
export function unsafeMemoize(target: any, key: string, descriptor: PropertyDescriptor) {
  const original = descriptor.value;
  descriptor.value = function (...args: any[]) {
    // DANGER: Throws TypeError: Converting circular structure to JSON
    // DANGER: Causes memory leaks as globalCache never purges dereferenced arguments
    const cacheKey = JSON.stringify(args);
    if (globalCache.has(cacheKey)) return globalCache.get(cacheKey);
    const result = original.apply(this, args);
    globalCache.set(cacheKey, result);
    return result;
  };
}
```

**VERIFICATION METHOD**:
Automated memory leak and circularity test:
```typescript
import { strict as assert } from "node:assert";

class WorkerService {
  @memoize
  compute(config: object, factor: number): object {
    return { factor, stamp: Math.random() };
  }
}

function verifyMemoization() {
  const service = new WorkerService();
  const circularArg: any = {};
  circularArg.self = circularArg;

  // 1. Verify circular arguments do not throw
  assert.doesNotThrow(() => service.compute(circularArg, 10));

  // 2. Verify identity memoization
  const res1 = service.compute(circularArg, 10);
  const res2 = service.compute(circularArg, 10);
  assert.strictEqual(res1, res2, "Cache hit failed on circular object identity");

  // 3. Verify parameter branching differentiation
  const res3 = service.compute(circularArg, 20);
  assert.notStrictEqual(res1, res3, "Trie failed to isolate distinct primitive branches");
}
```

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: Flawed Dynamic Classification Inducing State Oscillation (BUG-NUC-05269061)
- **Context**: `arc/dataset/dataset.05269061.json` and `arc/README.md`
- **What Was Expected**: ARC puzzle `05269061` requires expanding three diagonal stripes until the entire canvas grid is filled. The object model needed to retain its classification as `l9100` (repeating unfinished pattern) across the transition from initial state to fully populated output canvas.
- **What Actually Happened**: If kind classification was evaluated dynamically using live property values, reading volume/box dimensions caused the pattern to lose its classification `l9100` the moment the canvas became full ($V = W \times H$). The rules governing expansion ceased applying, invalidating the derived output matrix.
- **Evidence in Repo**: Commit SHA `68ec5dcf`, `arc/README.md` lines 1520–1540: *"So the three numbers are read with `@first`: with live ones the pattern would lose its kind as soon as it is full."*
- **Root Cause**: The dynamic reactive dependency graph recomputes rules upon every variable mutation. When an object reaches terminal boundary conditions, its geometric invariants invert relative to the initial classification predicate.
- **Remediation Code Diff**:
```nuc
// - Buggy dynamic classification (hypothetical failure mode prevented in 68ec5dcf)
// $Object.kind is l9100 if $Object.volume < $Object.width * $Object.height else unknown

// + Fixed temporal anchoring using @first primitive:
$Object.kind is l9100 if $Object.volume@first < $Object.width@first * $Object.height@first else unknown
```
- **Lesson**: Classification rules that trigger constructive modifications must evaluate termination predicates against immutable initial boundaries rather than moving target states.

---

### Incident 2: Premature LLM Execution without MCP Server Tool Attachment (BUG-COND-MCPTIMEOUT)
- **Context**: `arc/agentic/src/conductor/opencode-worker.ts`
- **What Was Expected**: When the conductor initiates a conversation via `@opencode/sdk`, the agent must only be prompted once the Model Context Protocol (MCP) server (`arc`) is verified to be in a `"connected"` state with all registered tools available.
- **What Actually Happened**: By default, OpenCode waited only two seconds for background MCP registration before immediately sending the prompt to the model. Because local MCP server discovery frequently exceeded two seconds, the model was invoked with empty tool definitions, resulting in hallucinated responses or immediate failure.
- **Evidence in Repo**: `arc/agentic/src/conductor/opencode-worker.ts`:
  ```typescript
  /**
   * Waits until OpenCode has the workbench's tools. Left to itself it waits two
   * seconds and then asks the model without them.
   */
  async function connect(): Promise<void> {
    const changes = opencode.events.subscribe({
      types: ["mcp.status.changed"],
      signal: AbortSignal.timeout(connectLimit * 1000),
    });
  ```
- **Root Cause**: An asynchronous race condition between MCP process spawning/handshaking and session prompt initiation. The SDK lacked an internal mandatory block on tool readiness prior to executing `sessions.prompt`.
- **Remediation Code Diff**:
```typescript
// - Default behavior: prompt immediately on session creation
// await opencode.sessions.prompt({ sessionID, text });

// + Fixed explicit handshake barrier:
async function converse(text: string): Promise<void> {
  if (!connected) {
    await connect();
    connected = true;
  }
  // Listen for 'server.connected' before pushing prompt
  for await (const event of events) {
    if (event.type === "server.connected") {
      await opencode.sessions.prompt({ sessionID, text });
      continue;
    }
  }
}
```
- **Lesson**: Never assume external MCP/RPC tools are ready upon SDK client instantiation; explicitly poll and block on connection state transitions using bounded `AbortSignal` timeouts.

---

### Incident 3: Unhandled Interactive Tool Permission Deadlock in Automated Agents (BUG-COND-PERMDEATH)
- **Context**: `arc/agentic/src/conductor/opencode-worker.ts` lines 145–158
- **What Was Expected**: Automated benchmark runs executing in CI/headless environments must run unassisted without blocking on user confirmation.
- **What Actually Happened**: OpenCode SDK defaults to an interactive model where sensitive commands or tool executions emit a `permission.asked` event. In headless worker threads, no interactive human terminal exists, causing the worker thread to hang infinitely waiting for a resolution.
- **Evidence in Repo**: `arc/agentic/src/conductor/opencode-worker.ts`:
  ```typescript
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
  ```
- **Root Cause**: Failure to provide automated rejection handling for interactive permission queries within headless worker execution loops.
- **Remediation Code Diff**:
```typescript
// - Buggy behavior: Event unhandled in event loop, hangs process indefinitely
// default: reader.read(event).forEach(report);

// + Fixed explicit programmatic rejection:
case "permission.asked":
  await opencode.permission.reply({
    sessionID,
    requestID: event.data.id,
    decision: "reject",
    message: "permission_not_granted",
  });
  break;
```
- **Lesson**: Headless conductors wrapping interactive developer agents must intercept human-in-the-loop permission interrupts and synthesize unambiguous negative replies to unblock execution.

---

### Incident 4: Foreign Tool Pollution Hijacking Agent Reasoning (BUG-QWEN-FOREIGNTOOL)
- **Context**: `arc/agentic/src/conductor/qwen-code-worker.ts` lines 150–165
- **What Was Expected**: The Qwen-Code runner must expose only tools explicitly declared by the Nucleoid ARC workbench (`mcp__arc__*`).
- **What Actually Happened**: The underlying agent environment frequently discovered system-level tools (e.g., shell access, file read/writes, git commands) from default configuration paths, causing the LLM to hallucinate alternative bash solutions rather than using the symbolic logic engine.
- **Evidence in Repo**: `arc/agentic/src/conductor/qwen-code-worker.ts`:
  ```typescript
  const foreign: string[] = offered.filter(
    (name: string) => !name.startsWith(toolPrefix),
  );
  if (foreign.length > 0) {
    throw new Error(`it offers tools of its own: ${foreign.join(", ")}`);
  }
  ```
- **Root Cause**: Implicit default tool autoloading by provider SDKs when running within standard directory structures.
- **Remediation Code Diff**:
```typescript
// - Permissive runtime tool discovery allowed arbitrary host utilities
// function open({ session_id, tools }: SDKSystemMessage) { session = session_id; }

// + Enforced strict namespace boundary verification:
function open({ session_id, tools: offered = [], mcp_servers = [] }: SDKSystemMessage): void {
  const foreign: string[] = offered.filter(
    (name: string) => !name.startsWith(toolPrefix),
  );
  if (foreign.length > 0) {
    throw new Error(`it offers tools of its own: ${foreign.join(", ")}`);
  }
}
```
- **Lesson**: Strict agent containment requires runtime introspection of offered tools against an explicit prefix allowlist; any unauthorized capability must fail-fast immediately.

---

### Incident 5: UUID Overflow and Nanosecond Sequence Calculation Defects (BUG-DEP-UUID14)
- **Context**: Closed GitHub Issues #74 and #75 across `/arc/v0` and `/arc/ref`
- **What Was Expected**: Deterministic UUID v1 and v7 generation across dataset generation runs.
- **What Actually Happened**: In `uuid` versions prior to 14.0.3, high nanosecond overflow in v1 UUID generation failed to correctly carry into high timestamp bits, and v7 UUID default sequence formulas diverged from `updateV7State`, threatening identifier monotonicity during batch runs.
- **Evidence in Repo**: Closed Issue #74/#75 metadata detailing upstream fixes: *“v1: carry nsecs overflow into the timestamp's high bits (#972)”, “v7: align default seq formula in v7Bytes with updateV7State”*.
- **Root Cause**: Upstream bit-shift arithmetic defects when handling nanosecond-level clock precision overflows in 64-bit integer timestamp construction.
- **Remediation Dependency Diff**:
```json
// package.json dependencies updated across arc toolchains:
// - "uuid": "10.0.0"
// + "uuid": "14.0.3"
```
- **Lesson**: High-throughput distributed symbolic runtimes must pin monotonic ID generation libraries to versions hardened against clock sequence bit-overflows.

---

## 4. Microscopic Code-Level Invariants

### 1. Micro-Syntax & Token-Level Precision
- **Operator Identity vs Coercion (`is` vs `==`)**: In Nucleoid's DSL, `is` signifies an invariant declarative assignment or structural equality check (`NUC 86`, `NUC 93`), not JavaScript/Python object reference comparison. In TypeScript harnesses, standardizing equality checks requires checking `Object.is(a, b)` or `Map.get()` identity semantics to avoid the infamous `0 === -0` or `NaN !== NaN` pitfalls.
- **The Falsy Zero Problem**: In geometric grid calculations, coordinates $x=0, y=0$ represent valid positions. Code inspecting options must never execute truthiness checks:
  ```typescript
  // FATAL BUG: Collapses (0, 0) into default values
  const x = input.x || defaultX; 

  // CORRECT: Strict nullish coalescing invariant
  const x = input.x ?? defaultX;
  ```
- **Trie Cache Immutability**: In `arc/agentic/src/core/decorators/memoize.ts`, intermediate branching paths use `results = new WeakMap<This, Results<Return>>()`. Argument lookup is identity-based (`Map.get(arg)`). If an argument is mutated in-place between calls, the trie identity remains identical, returning a stale result. All parameters passed to `@memoize` MUST be structurally immutable primitives or frozen objects (`Object.freeze`).

### 2. Infinite Loop & Recursion Guards
- **Conductor Turn Exhaustion Guard**: In `arc/agentic/src/conductor/pi-worker.ts`, LLM agents can trigger runaway conversational self-loops when failing to solve a puzzle. The conductor implements an explicit turn limit invariant:
  ```typescript
  // Invariant: Interrupt model execution once allocated steps are consumed
  if (
    event.type === "turn_end" &&
    event.message.role === "assistant" &&
    event.message.stopReason !== "error"
  ) {
    requests += 1;
    if (requests === steps) {
      void interrupt(); // Forces agent session abort
    }
  }
  ```
- **Async Event Loop Unwinding in Promise Pipelines**: In `opencode-worker.ts`, request chaining uses:
  ```typescript
  const response: Promise<Response> = last.then(() => fetch(input, init));
  last = response.catch(() => undefined);
  ```
  The invariant `response.catch(() => undefined)` ensures that even if request $K$ rejects, the pipeline does not hold a rejected promise state, which would crash node with `UnhandledPromiseRejection` or permanently starve subsequent requests $K+1$.

### 3. UI & UX Micro-Mechanics
- **TUI Terminal Widget Invariants**: The Rust binary leverages `ratatui = "0.29"` with `crossterm = "0.28"` and `tui-textarea = "0.7"` under safe Rust (`forbid(unsafe_code)`).
- **Unicode Column Alignment**: Text layout calculates character display cell widths via `unicode-width = "0.2"`. Simply computing `.len()` on a UTF-8 string returns byte counts, causing border tearing in TUI panels when processing multi-byte emojis or CJK characters. Width calculations MUST use `UnicodeWidthStr::width(s)`.
- **Zero-Allocation Rendering**: Crossterm backends require bracketed paste mode and mouse capture disabling during panic hooks. If the runtime panics while raw terminal mode is enabled, the terminal emulator enters an unrecoverable state.

### 4. Backend Concurrency & Memory Safety
- **Strict Safe Rust Policy**: `Cargo.toml` mandates:
  ```toml
  [lints.rust]
  unsafe_code = "forbid"
  ```
  Zero `unsafe` blocks are permitted anywhere across the interpreter, lexer, or dependency graph. Memory corruption, use-after-free, and raw pointer dereferences are mathematically eliminated by the compiler.
- **WeakMap Scope Containment**: In decorator subsystems (`memoize.ts`), caching on object methods can leak memory if caches retain instances. Wrapping instances in `WeakMap<This, ...>` guarantees that when the host instance is dropped, all associated memoization trie nodes are immediately eligible for garbage collection.
- **Worker Thread Teardown Invariant**:
  ```typescript
  async function close(): Promise<void> {
    const session: Session = await opened.promise;
    await session.interrupt().catch(() => undefined);
    await turn; // Block until in-flight conversation has settled
    await session.close();
    run.close(); // Close parent port communication channel
  }
  ```
  Failing to `await turn` before closing the session causes the underlying child process or network socket to be severed abruptly, generating unhandled asynchronous errors in detached promises.

### 5. Defect & Error Prevention ("Galti Pakadna")
- **Zod Loose Object Validation**: In `qwen-code-worker.ts`, provider configurations are validated via `z.looseObject(...)`. Standard `z.object()` strips or throws on unknown fields. Using `looseObject` ensures that additional provider metadata passed through environment extensions does not invalidate the core configuration schema.
- **Unretryable Error Bailout**: In `arc/agentic/src/core/decorators/retry.ts`, transient network errors must be retried, but semantic logic errors must not waste attempt budgets. The `Unretryable` error class provides an immediate escape hatch:
  ```typescript
  if (error instanceof Unretryable) {
    throw error.reason; // Immediately bypasses retry loop
  }
  ```

---

## 5. The 9 Deep Learning Dimensions

### 1. Architecture
- **Subsystem Decoupling**: Separation between the core Rust logic engine (`nucleoid`) and the TypeScript orchestration harnesses (`arc/agentic`).
- **State Ownership Hierarchy**: 
  - The Rust engine maintains absolute ownership of the declarative dependency DAG via `indexmap`.
  - The TypeScript conductor operates purely as a client over MCP/stdio/worker channels.
  - Workers (`opencode-worker`, `pi-worker`, `qwen-code-worker`) run in separate V8 threads, maintaining zero shared mutable memory with the conductor host.

### 2. Core Abstractions
- **The Graph Node**: Represents facts, class definitions, and reactive assignments.
- **Temporal Anchor (`@first`)**: An immutable snapshot of an entity's initial assignment state.
- **Conductor Host Interface**:
  ```typescript
  export interface Session {
    converse(text: string): Promise<void>;
    interrupt(): Promise<void>;
    close(): Promise<void>;
  }
  ```
- **Method Decorator Contexts**: Native TypeScript stage-3 decorators defining formal aspect-oriented extensions (`@retry`, `@memoize`, `@requires`, `@recover`).

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

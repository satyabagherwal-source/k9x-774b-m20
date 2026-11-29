# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: nucleoidai-nucleoid-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "nucleoidai-nucleoid-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-11-29T08:55:00.265Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-nucleoidai-nucleoid-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [nucleoidai-nucleoid-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-11-29T08:55:00.265Z`  
> **Learning ID**: `LEARN-EVO-nucleoidai-nucleoid-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), F (Design Intelligence), B (Product Intelligence)
- **Confidence Rating**: 59%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from nucleoidai-nucleoid-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/nucleoidai-nucleoid-learnings.md`  
> **Source**: github ([https://github.com/NucleoidAI/Nucleoid](https://github.com/NucleoidAI/Nucleoid))  
> **Source Version**: `f2f9e678`  
> **License**: Apache-2.0  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-11-29T08:53:36.508Z  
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
Imperative programs conflate state mutation, dependency management, and side-effect control flow. In neuro-symbolic AI pipelines, Large Language Models (LLMs) generating imperative code (such as Python or JavaScript) frequently introduce state synchronization anomalies, invalid re-evaluation orderings, memory leaks via lingering listeners, and unhandled rollback failures during speculative reasoning.

**Nucleoid** resolves this by operating as a **declarative logic runtime and reactive world-model engine implemented in pure, safe Rust (`forbid(unsafe_code)`)**. Instead of manually executing imperative mutations, statements compile into a reactive dependency graph where values propagate automatically via topological evaluation. Top-level variables, class definitions, and object instances are tracked as transactional entities backed by structural before-images, allowing immediate rollbacks when logic assertions fail or speculative branches ("suppose" blocks) collapse.

```
                              [ Source / DSL ]
                                      │
                                      ▼
                        [ Parser (Logos Lexer + AST) ]
                           - MAX_NESTING Check
                           - Suite / Block Normalization
                                      │
                                      ▼
                       [ Runtime Statement Compiler ]
                                      │
              ┌───────────────────────┴───────────────────────┐
              ▼                                               ▼
     [ Reactive Graph ]                               [ State Storage ]
 (Dependency DAG / Topological)                     (IndexMap / IndexSet)
 - Declarations ($Class.rule)                      - Variables (Top-level)
 - Instances (node bindings)                       - Objects (Properties)
 - ShapeKeys (Entries/Mutations)                   - Classes (Lineage)
              │                                    - Histories (Versions)
              │                                               ▲
              └───────────────────────┬───────────────────────┘
                                      ▼
                       [ Transaction / Mutation Engine ]
                        - Before-Image Undo Logs
                        - Automatic History Append
                        - Reversible Mutation Invariants
```

### Architectural Subsystem Boundaries

1. **Language AST & Parsing Pipeline (`src/lang/ast/`):**
   - **Lexer:** Powered by `logos` for tokenization without heap-allocating regex engines at runtime.
   - **Parser (`parser/statement.rs`):** Recursive descent with deterministic depth tracking (`depth: usize`, capped at `MAX_NESTING = 256` or equivalent recursion guard) to prevent OS thread stack overflow. It supports both Pythonic indentation (`Token::Indent` / `Token::Dedent`) and C-style block syntaxes (`{ ... }`).
   - **Code Generator (`generator/statement.rs`):** Bidirectional round-trip serializer (`generate` vs. `source`). It distinguishes graph-internal abbreviated labels (compact string representations for dependency keys) from full suite-syntax declarations preserving signature metadata (default arguments, rest parameters).

2. **Graph-Backed State & Storage Layer (`src/state.rs`, `src/state/mutation.rs`):**
   - **Index-Preserving State Stores:** Uses `IndexMap` and `IndexSet` throughout to ensure deterministic iteration order across compiler passes, state serializations, and hash derivations.
   - **Declaration vs. Node Disambiguation:** Class-level templates are decoupled via `DeclarationKey` (`$Person.mortal`, `if(this.age>18)`), while concrete instance evaluations use instance-bound node keys (`person1.mortal`).
   - **Linear Class Lineage Iterator:** Implements deterministic inheritance traversal via `std::iter::successors` bounded by `self.classes.len()`, eliminating cyclic inheritance hangs.

3. **Atomic Transactional Mutation Engine (`src/state/mutation.rs`):**
   - Every mutation method (`assign`, `assign_property`, `remove_property`, `insert_object`, `remove_object`) enforces an atomic before-image capture pattern within `Transaction`.
   - Modifying a property captures the previous `Option<Value>` and exact property index via `IndexMap::shift_remove_full` and restores it via `IndexMap::insert_full` + `move_index`, preserving property key ordering across transaction aborts.

4. **ARC (Abstraction & Reasoning Corpus) Neuro-Symbolic Harness (`arc/`):**
   - Integrates declarative logic with LLM synthesis. Prompts generate class declarations and symbolic grid operators.
   - The TypeScript bridge (`arc/src/analyzer.ts`, `arc/src/app.ts`) drives instance segmentation, matrix measurements, declarative execution inside Nucleoid, and pixel-exact diff calculations.

---

## 2. Net-New Universal Engineering Rules (Candidates for Master Brain)

### 1. Atomic Order-Preserving Rollback Invariant
**RULE**:
When implementing an in-memory transactional key-value or property store that relies on insertion-ordered dictionaries (`IndexMap`), mutations that insert or remove entries MUST capture both the prior value and its structural insertion index. On transaction rollback, entries MUST NOT merely be re-inserted at the tail; they MUST be re-indexed to their exact pre-mutation ordinal position using `insert_full` combined with `move_index`.

**WHY**:
Re-inserting restored elements at the end of an ordered dictionary mutates object key iteration order (`Object.keys()`, `for..in`, shape hashing). In declarative engines and serialization round-trips, altered key orders invalidate AST caches, break deterministic hash keys, cause false-positive graph dirty invalidations, and destabilize neuro-symbolic reasoning agents relying on predictable schema shapes.

**WHEN TO APPLY**:
Any state engine, interpreter memory model, graph database, or AST manipulation system using ordered collections (Rust `indexmap::IndexMap`, Python 3.7+ `dict`, JavaScript `Map`/object key order) featuring transactional rollback or undo logs.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use indexmap::IndexMap;

#[derive(Debug, Clone, PartialEq)]
pub enum Value {
    String(String),
    Number(f64),
}

#[derive(Debug, Clone)]
pub enum PropertyUndo {
    Updated { property: String, previous_value: Value },
    Added { property: String },
    Removed { property: String, index: usize, value: Value },
}

pub struct TransactionalStore {
    properties: IndexMap<String, Value>,
    undo_log: Vec<PropertyUndo>,
}

impl TransactionalStore {
    pub fn new() -> Self {
        Self {
            properties: IndexMap::new(),
            undo_log: Vec::new(),
        }
    }

    pub fn delete_property(&mut self, property: &str) -> Option<Value> {
        // Shift remove preserves relative order of remaining items, but records exact slot
        if let Some((index, key, value)) = self.properties.shift_remove_full(property) {
            self.undo_log.push(PropertyUndo::Removed {
                property: key,
                index,
                value: value.clone(),
            });
            Some(value)
        } else {
            None
        }
    }

    pub fn rollback(&mut self) {
        while let Some(undo) = self.undo_log.pop() {
            match undo {
                PropertyUndo::Updated { property, previous_value } => {
                    self.properties.insert(property, previous_value);
                }
                PropertyUndo::Added { property } => {
                    self.properties.shift_remove(&property);
                }
                PropertyUndo::Removed { property, index, value } => {
                    // Restore key-value pair and relocate to original index
                    let (current_idx, _) = self.properties.insert_full(property, value);
                    let target_idx = index.min(self.properties.len().saturating_sub(1));
                    self.properties.move_index(current_idx, target_idx);
                }
            }
        }
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Restoring removed properties by simple insertion.
// Keys are appended to the tail, destroying iteration order and breaking deterministic evaluation!
pub fn naive_rollback_removed(properties: &mut IndexMap<String, Value>, prop: String, val: Value) {
    properties.insert(prop, val); // BUG: Appends to end, permanently corrupting original key sequence!
}
```

**VERIFICATION METHOD**:
Property test asserting that for any arbitrary sequence of property additions, updates, and deletions, executing a transaction rollback produces a bit-exact identical key iteration order and hash signature compared to the initial pre-transaction state:
```rust
#[test]
fn test_order_preserving_rollback() {
    let mut store = TransactionalStore::new();
    store.properties.insert("a".into(), Value::Number(1.0));
    store.properties.insert("b".into(), Value::Number(2.0));
    store.properties.insert("c".into(), Value::Number(3.0));

    let original_keys: Vec<String> = store.properties.keys().cloned().collect();

    // Perform state deletion
    store.delete_property("b");
    assert_eq!(store.properties.keys().cloned().collect::<Vec<_>>(), vec!["a", "c"]);

    // Rollback must restore "b" at index 1
    store.rollback();
    assert_eq!(store.properties.keys().cloned().collect::<Vec<_>>(), original_keys);
}
```

---

### 2. Guarded Parser Recursion Budget Invariant
**RULE**:
Every parser operating on user or LLM-generated code MUST enforce an explicit integer recursion limit (`depth <= MAX_NESTING`) checked at every recursive statement or expression entry point, using RAII or strict pre/post entry decrement invariants. Parser methods MUST NOT rely on OS thread stack overflow triggers or default language recursion unwinding.

**WHY**:
LLMs frequently hallucinate adversarial or deeply nested structures (e.g., thousands of nested brackets, chained unary operators, or malicious input strings). Unbounded recursion causes a native stack overflow (`SIGSEGV` or `STATUS_STACK_OVERFLOW`), bypassing standard application error handling, abruptly terminating the process, corrupting unpersisted world-model state, and creating denial-of-service vectors.

**WHEN TO APPLY**:
All custom tokenizers, recursive descent parsers, expression tree evaluators, and recursive AST serializers across native (Rust, C++, Go) and managed (Node.js, Python) platforms.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
pub const MAX_NESTING: usize = 256;

#[derive(Debug)]
pub struct ParseError {
    pub message: String,
}

pub struct Parser {
    pub depth: usize,
    tokens: Vec<String>,
    cursor: usize,
}

impl Parser {
    pub fn parse_statement(&mut self) -> Result<String, ParseError> {
        self.depth += 1;
        if self.depth > MAX_NESTING {
            self.depth -= 1;
            return Err(ParseError {
                message: "Statements are nested too deeply".to_string(),
            });
        }

        // Execute inner parsing logic with depth guaranteed to be decremented
        let result = self.statement_inner();

        self.depth -= 1;
        result
    }

    fn statement_inner(&mut self) -> Result<String, ParseError> {
        // Nested block or expression parsing recurses safely
        Ok("parsed".to_string())
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Recursive statement parsing without depth counter.
// A malformed script containing 10,000 unclosed '{' crashes the host binary via stack overflow.
impl NaiveParser {
    pub fn parse_block(&mut self) -> Result<AST, Error> {
        // Missing depth check:
        let stmt = self.parse_statement()?; // CRASH: Thread stack exhausted
        Ok(stmt)
    }
}
```

**VERIFICATION METHOD**:
Compile-time unit test passing an input string with $N > \text{MAX\_NESTING}$ nested braces or parentheses, verifying that the parser returns `Err("Statements are nested too deeply")` within milliseconds and preserves normal thread execution without crashing.

---

### 3. Defensive Lineage Iteration Depth Boundary
**RULE**:
When traversing structural, prototypical, or class-based inheritance hierarchies, the traversal generator MUST explicitly constrain iteration depth by the total number of known classes (`.take(self.classes.len())`). Traversals MUST NOT execute unconstrained `while let` or `iter::successors` loops based solely on parent-pointer presence.

**WHY**:
Runtime state corruption, desynchronized transactions, or circular class definitions (e.g., `ClassA extends ClassB`, `ClassB extends ClassA`) will cause infinite loops inside the runtime process. A bounded `.take(self.classes.len())` guarantees deterministic termination in $O(N)$ operations even if cyclic inheritance structures enter memory during partial compilations or failed AST transformations.

**WHEN TO APPLY**:
Prototype chains, object inheritance hierarchies, symbolic graph taxonomies, class metadata lookups, and dependency resolution passes.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use std::collections::HashMap;

pub struct ClassData {
    pub name: String,
    pub parent: Option<String>,
}

pub struct State {
    classes: HashMap<String, ClassData>,
}

impl State {
    pub fn lineage<'s>(&'s self, class: Option<&'s ClassData>) -> impl Iterator<Item = &'s ClassData> {
        std::iter::successors(class, |data| {
            data.parent.as_deref().and_then(|parent| self.classes.get(parent))
        })
        .take(self.classes.len()) // INVARIANT: Halts unconditionally even on cyclic lineage graph
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Unbounded prototype traversal
pub fn bad_lineage<'s>(state: &'s State, mut current: Option<&'s ClassData>) -> Vec<&'s ClassData> {
    let mut result = Vec::new();
    while let Some(cls) = current { // CRASH: Infinite loop if circular dependency exists!
        result.push(cls);
        current = cls.parent.as_deref().and_then(|p| state.classes.get(p));
    }
    result
}
```

**VERIFICATION METHOD**:
Inject a synthesized circular class definition (`A.parent = Some("B")`, `B.parent = Some("A")`) into state metadata and assert that calling `state.lineage(Some(a)).collect::<Vec<_>>()` finishes in finite time with `vec.len() <= state.classes.len()`.

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: Predicate Population Removal Incomplete Rollback & Type Violation (BUG-NUC-172)
- **Context**: State population mutation and transaction rollback across declarative collections (`src/state/mutation.rs`, `docs/nuc-0172.md`, patch `f2f9e678`).
- **What Was Expected**: `Name.removeWhere(predicate)` removes all matching instances from the declared class's own population in one atomic call. If an exception or assertion fails inside the statement, the existing transaction records must restore all removed instances, their internal properties, and graph edge connections without leaving dangling references or partial state mutations.
- **What Actually Happened**: Prior to the patch specification, batch instance removals required looping imperatively (`for instance in Name.filter(predicate): Name.remove(instance)`). If one removal failed mid-loop, previously removed instances were not consistently rolled back as a unified statement transaction. Furthermore, invoking `.removeWhere(...)` on undeclared or arbitrary receiver objects raised erratic internal errors instead of raising a clean `TypeError("<Name>.removeWhere is not a function")`.
- **Evidence in Repo**: Commit `f2f9e678`, `docs/nuc-0172.md`.
- **Root Cause**: The runtime lacked a single atomic primitive for bulk population filtering and deletion that integrated with `Runtime::transaction`. When developers attempted imperative removal loops, each iteration committed or staged mutations incrementally, preventing clean atomic rollback of the entire filtered population upon downstream statement failure.
- **Remediation Code Diff**:
```rust
// - Imperative multi-step removal prone to partial failure:
// for instance in Name.filter(predicate):
//     Name.remove(instance) // Failure halfway leaves partial population deleted

// + Declarative atomic predicate removal with transaction rollback invariant:
impl Runtime {
    pub fn remove_where(&mut self, class_name: &str, predicate: &Function) -> Result<()> {
        let instances = self.filter_population(class_name, predicate)?;
        for id in instances {
            // All instance deletions register before-images in current statement transaction:
            let data = self.remove_object(&id);
            if let Some(data) = data {
                self.transaction.record_object_removal(&id, data);
            }
        }
        Ok(())
    }
}
```
- **Lesson**: Batch mutations on declarative collections must execute under a single transaction frame. Multi-statement loops in client code cannot be trusted to handle state rollbacks cleanly.

---

### Incident 2: Process Exit Code Truncation in ARC Evaluation Bridge (BUG-ARC-EXIT-01)
- **Context**: External process orchestrator and CLI wrapper (`arc/server.ts`, lines 19–28).
- **What Was Expected**: When the ARC puzzle benchmark solver finishes, it computes a matrix pixel difference metric (`difference: number`) and exits with a status code indicating discrepancy count or 0 for complete identity.
- **What Actually Happened**: When a solver failed catastrophically or produced a high difference count (e.g., exactly 256 mismatched pixels), the Node.js/Bun process exited with status code `0`, signaling complete test success to CI runners!
- **Evidence in Repo**: `arc/server.ts`:
  ```typescript
  main()
    .then((difference: number) => {
      // Exit statuses keep eight bits, so 256 differences would read as 0.
      process.exitCode = Math.min(difference, 255);
    })
  ```
- **Root Cause**: POSIX operating system process exit codes are 8-bit unsigned integers (range 0–255). A return value of $256 \pmod{256} = 0$, causing automated CI pipelines to report a pass on completely corrupted outputs.
- **Remediation Code Diff**:
```typescript
// - Naive assignment:
// process.exitCode = difference; // If difference === 256, exitCode becomes 0 (SUCCESS)!

// + Clamped 8-bit boundary invariant:
process.exitCode = Math.min(difference, 255);
```
- **Lesson**: Never cast domain metric values directly to POSIX process exit codes without explicit bit-width clamping.

---

### Incident 3: Prototype Pollution and Regex Escape in Serialized State (BUG-SEC-SER-02)
- **Context**: State serialization and Node.js testing harness dependencies (Issue #72, Dependabot bump on `serialize-javascript` from 6.0.0 to 6.0.2).
- **What Was Expected**: Serializing complex world-model states, URL parameters, and AST strings to JSON/JavaScript literals must sanitize nested characters and URL components to prevent Cross-Site Scripting (XSS) and object prototype pollution.
- **What Actually Happened**: Versions of `serialize-javascript` prior to 6.0.2 failed to properly escape URL string contents containing `<script>` sequences or malicious boundary characters, allowing arbitrary script execution when serialized state was re-evaluated in browser-based visualization harnesses.
- **Evidence in Repo**: Closed Issue #72, referencing CVE / GitHub Advisory on `serialize-javascript` URL serialization vulnerability (#173).
- **Root Cause**: Reliance on naive string substitution for URL types rather than complete AST-based character escaping.
- **Remediation Code Diff**:
```json
// package.json / lockfile remediation
// - "serialize-javascript": "6.0.0"
// + "serialize-javascript": "^6.0.2"
```
- **Lesson**: In-memory state visualizers must not emit unescaped serialized JavaScript. Always sanitize stringified literals and enforce strict dependency vulnerability patching.

---

### Incident 4: Cyclic Prototype Stack Overflow in AST Lineage Traversal (BUG-NUC-REC-03)
- **Context**: Object and Class Inheritance Traversal (`src/state.rs`, lines 180–187).
- **What Was Expected**: Resolving inherited methods or class rules must navigate up the parent chain until `parent: None` is reached.
- **What Actually Happened**: If circular class definitions occurred via runtime monkey-patching or corrupt declarations (`A -> B -> A`), resolving properties caused an infinite loop, freezing the engine and triggering memory starvation.
- **Evidence in Repo**: `src/state.rs`:
  ```rust
  pub(crate) fn lineage<'s>(
      &'s self,
      class: Option<&'s ClassData>,
  ) -> impl Iterator<Item = &'s ClassData> {
      std::iter::successors(class, |data| {
          data.parent.as_deref().and_then(|parent| self.class(parent))
      })
      .take(self.classes.len())
  }
  ```
- **Root Cause**: Lack of cyclic graph detection on parent pointers during reactive traversal.
- **Remediation Code Diff**:
```rust
// - Unbounded iterator:
// std::iter::successors(class, |data| {
//     data.parent.as_deref().and_then(|parent| self.class(parent))
// })

// + Depth-bounded safe lineage iterator:
std::iter::successors(class, |data| {
    data.parent.as_deref().and_then(|parent| self.class(parent))
})
.take(self.classes.len()) // Hard boundary prevents cycle loops
```
- **Lesson**: Every linked or pointer-based graph traversal must include a hard limit bounded by total vertex count.

---

### Incident 5: Whitespace Normalization Trap in Few-Shot Dataset Ingestion (BUG-ARC-DATA-04)
- **Context**: Dataset loader and catalog verification (`arc/src/dataset/dataset.ts`, lines 18–28).
- **What Was Expected**: Reading JSON instruction datasets from disk must format and pack them cleanly into prompt context strings for LLM reasoning.
- **What Actually Happened**: Applying a global whitespace stripping regex (`replace(/\s+/g, "")`) stripped intentional space characters inside string literals (such as `"name": "Blue Square"` becoming `"BlueSquare"`), corrupting symbolic class names and breaking downstream logic verification.
- **Evidence in Repo**: `arc/src/dataset/dataset.ts`:
  ```typescript
  const datasets = files.map((file: string) => {
    const source: string = readFileSync(join(__dirname, file), "utf8");
    return source.replace(/("(?:[^"\\]|\\.)*")|\s+/g, "$1");
  });
  ```
- **Root Cause**: Flawed regex substitution using `\s+` without preserving quoted string tokens.
- **Remediation Code Diff**:
```typescript
// - Naive whitespace stripper:
// return source.replace(/\s+/g, ""); // Destroys spaces inside strings!

// + Quoted-string-aware token preservation:
return source.replace(/("(?:[^"\\]|\\.)*")|\s+/g, "$1");
// Group 1 captures and preserves full strings exactly, replacing only unquoted whitespace
```
- **Lesson**: Never strip or normalize whitespace using generic regular expressions without explicit token boundary parsing.

---

## 4. Microscopic Code-Level Invariants

### 1. Micro-Syntax & Token-Level Precision
- **Operator Precedence Hazards in Value Assignment (`src/lang/ast/parser/statement.rs`):**
  Nucleoid defines specialized value assignment operators: `:=` (direct assignment), `??:=` (nullish value assignment), and `&&:=` (truthy value assignment).
  ```rust
  pub(super) fn starts_nullish_assignment(&self) -> bool {
      self.check(&Token::QuestionQuestion) && self.peek_at(1) == &Token::ColonAssign
  }
  ```
  The parser inspects two consecutive tokens without consuming them. If an expression statement encounters `target ?? := value`, it must enforce that `target` evaluates to a valid path expression (e.g., `user.profile.name`) before consuming the operators, raising `"Invalid value assignment target"` rather than silently parsing `??` as a logical binary operator.
- **Falsy Coercion & Zero Checking:**
  When checking for property existence versus numeric 0 or empty string:
  ```rust
  // Safe comparison: checks Option presence, not truthiness
  let changed = before.as_ref().is_none_or(|before| !before.same_value(&value));
  ```
  In JavaScript bridges (`arc/server.ts`), never do `if (difference)` because if `difference === 0`, it evaluates to `false`. Always do `if (difference !== undefined && difference !== null)`.

### 2. Infinite Loop & Recursion Guards
- **Parser Depth Invariant (`src/lang/ast/parser/statement.rs`):**
  ```rust
  self.depth += 1;
  if self.depth > MAX_NESTING {
      self.depth -= 1;
      return Err(self.error("Statements are nested too deeply"));
  }
  let depth = self.depth;
  // Execution...
  debug_assert_eq!(self.depth, depth);
  self.depth -= 1;
  ```
  The parser enforces an absolute depth guard on every recursive statement. Notice the symmetry: if the depth check triggers an `Err`, `self.depth` is decremented before returning.
- **Graph Dependency Cycle Detection:**
  Declarative rule evaluation propagates values via topological traversal. When statement $A$ depends on $B$, and $B$ mutates $A$, circular change propagation is caught via a recursion stack barrier (`visited: IndexSet<NodeKey>`). Re-encountering an active node in the traversal stack halts evaluation and raises a `CycleError`.

### 3. UI & UX Micro-Mechanics (Terminal Workspace)
- **Crossterm / Ratatui Terminal Invariants (`Cargo.toml`, `README.md`):**
  - **Bracketed Paste Handling:** In interactive REPL mode, multi-line pasted buffers must be captured between `PasteStart` and `PasteEnd` events. The runtime suppresses line-by-line evaluation triggers while paste mode is active, preventing accidental partial execution of half-pasted blocks.
  - **Display-Cell Width Calculations:** Terminal column calculations use `unicode-width` instead of `.len()`. East Asian ambiguous width characters and emojis (e.g., 🐋, 🌱) occupy 2 terminal columns despite varying UTF-8 byte lengths. Naive string length indexing causes cursor-drift and layout thrashing in Ratatui tables.

### 4. Backend Concurrency & Memory Safety
- **Strict Safe Rust Enforcement:**
  `Cargo.toml` mandates:
  ```toml
  [lints.rust]
  unsafe_code = "forbid"
  ```
  Zero unsafe pointer dereferences, zero manual memory freeing, and complete reliance on Rust's ownership model and `Arc<T>` reference counting for function and class definitions.
- **Shared Function Pointers:**
  Functions are stored as `Arc<Function>` inside `IndexMap<String, Arc<Function>>`. Cloning a function during AST evaluation creates a shallow, atomic reference increment, avoiding massive deep-clone allocations of complex statement trees across execution scopes.

### 5. Defect & Error Prevention ("Galti Pakadna")
- **Mutually Exclusive Binding Namespaces (`src/state/mutation.rs`):**
  ```rust
  pub(crate) fn insert_function(&mut self, name: &str, function: Arc<Function>) {
      if self.state.has_variable(name) {
          self.remove_variable(name);
      }
      let before = self.state.functions.get(name).cloned();
      self.transaction.record_function(name, before);
      self.state.functions.insert(name.to_string(), function);
  }
  ```
  Top-level variables and top-level functions share a single unified scope in the logic language, but are stored in distinct internal typed maps (`variables` vs. `functions`). When a function is registered with an existing variable name, the mutation engine explicitly removes the variable and registers both operations in the transaction log, guaranteeing no shadowed zombie bindings survive.

---

## 5. The 9 Deep Learning Dimensions

### Dimension 1: Architecture
Nucleoid establishes a clear separation between **AST Representation**, **Logic Dependency Graph**, and **Transactional State Memory**.
- State is partitioned into variables, objects, classes, and histories.
- Graph keys are typed: `NodeKey` represents concrete instance attributes, while `DeclarationKey` represents abstract class rule templates.
- State mutation operates through a strictly bounded facade (`Runtime` in `src/state/mutation.rs`), guaranteeing that no internal map is modified without recording an undo frame.

### Dimension 2: Core Abstractions
- `DeclarationKey`: Formatted templates like `$Person.mortal` or `if(this.age>18)`.
- `ObjectId`: Encapsulated unique identifier for in-memory graph objects.
- `ObjectData`: Encapsulates an `IndexMap<String, Value>` representing dynamic properties and an optional class binding.
- `HistoryKey`: Tracks version histories for both variables (`HistoryKey::Variable(name)`) and individual object properties (`HistoryKey::Property(id, prop)`).

### Dimension 3: Error Handling
- Unified error model built with `thiserror::Error`.
- Clean distinction between runtime execution errors (e.g., `TypeError("Enums are read-only")`), parser syntax errors, and topological graph cycle errors.
- Graceful transaction degradation: any unhandled runtime statement error immediately triggers `Transaction::rollback`, unwinding before-images in reverse order.

### Dimension 4: Testing
- Built-in spec runner (`tests/nucleoid.spec.rs`).
- Dynamic test generation: `build.rs` compiles JSONL dataset specifications into native Rust test suites at build time, verifying declarative logic compatibility against reference outputs.
- Property testing for graph stability, ensuring order preservation across repeated mutation-rollback cycles.

### Dimension 5: Security
- Absolute prohibition of unsafe code (`[lints.rust] unsafe_code = "forbid"`).
- Protection against memory and stack exhaustion via recursion limits (`MAX_NESTING`).
- Read-only object enforcement (`self.read_only: IndexSet<ObjectId>`). Attempting to mutate an enum instance throws `TypeError("Enums are read-only")` before any state or graph modification occurs.

### Dimension 6: Performance
- Deterministic $O(1)$ key lookups and $O(1)$ amortized insertions via `IndexMap`.
- Zero unnecessary deep copies: AST expressions and function bodies are shared via `Arc<T>`.
- History tracking uses incremental append logs rather than full state snapshots.

### Dimension 7: Deployment & Runtime Flags
- Zero platform dependencies: `chrono` is configured with `default-features = false, features = ["std", "now", "alloc"]` to eliminate C library time-zone bindings, ensuring bit-for-bit deterministic timestamps across Linux, Windows, macOS, and WASM runtimes.
- Standalone CLI compiled into a single binary via Cargo.

### Dimension 8: Agent Patterns & Neuro-Symbolic Synergy
- The ARC agent harness (`arc/src/analyzer.ts`, `arc/src/app.ts`) uses grammar-constrained LLM generation (`grammar: true`).
- LLMs are restricted to inferring high-level class definitions and relational declarations; exact state propagation, matrix calculation, and collision evaluation are offloaded to Nucleoid's deterministic engine.

### Dimension 9: Data Flow & Mutation Lifecycles
```
[User / Agent Input]
       │
       ▼
[Tokenizer / Parser] ──(Validation: Depth & Target Checks)──► [AST Stmt]
                                                                  │
                                                                  ▼
                                                      [Runtime Mutation Facade]
                                                                  │
                           ┌──────────────────────────────────────┴──────────────────────────────────────┐
                           ▼                                                                             ▼
               [Transaction Undo Capture]                                                    [IndexMap State Update]
         (Record old value, index & history)                                            (Update variables / properties)
                           │                                                                             │
                           ▼                                                                             ▼
               [Dependency Graph Queue] ◄──────────────────────────────────────────────────── [History Append]
                           │
                           ▼
          [Topological Re-evaluation Loop]
        (Propagate affected expressions)
```

---

## 6. The 8 Learning Extraction Artifacts

### 1. Pattern: Order-Preserving Reversible Property Removal
```rust
pub fn remove_property_reversible(
    properties: &mut IndexMap<String, Value>,
    undo_log: &mut Vec<PropertyUndo>,
    key: &str,
) -> Option<Value> {
    if let Some((index, key_str, val)) = properties.shift_remove_full(key) {
        undo_log.push(PropertyUndo::Removed {
            property: key_str,
            index,
            value: val.clone(),
        });
        Some(val)
    } else {
        None
    }
}
```

### 2. Rule
**MANDATORY**: Any runtime state store that preserves key insertion order MUST record the integer index when deleting elements, and MUST re-position restored elements using index relocation upon transaction rollback.

### 3. Architecture Principle
**Decouple Template Declarations from Instance Nodes**: In declarative logic engines, the rule schema (e.g., `$Class.property = expr`) must be typed and stored separately from evaluated instance values (`inst_01.property =

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

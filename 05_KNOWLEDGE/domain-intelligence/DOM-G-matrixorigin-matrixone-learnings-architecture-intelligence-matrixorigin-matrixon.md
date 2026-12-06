# Domain G — Architecture Intelligence: Architecture Intelligence: matrixorigin-matrixone-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "matrixorigin-matrixone-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-06T08:26:58.113Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-matrixorigin-matrixone-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [matrixorigin-matrixone-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-06T08:26:58.113Z`  
> **Learning ID**: `LEARN-EVO-matrixorigin-matrixone-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 59%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from matrixorigin-matrixone-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/matrixorigin-matrixone-learnings.md`  
> **Source**: github ([https://github.com/matrixorigin/matrixone](https://github.com/matrixorigin/matrixone))  
> **Source Version**: `38db73c9`  
> **License**: Apache-2.0  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-06T08:25:34.764Z  
> **Learning ID**: `learn-github-matrixorigin-matrixone`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): matrixorigin/matrixone

---

## 1. Executive Forensic Architecture & System Mechanics

MatrixOne is a distributed, cloud-native Hyper-converged Search/Transactional/Analytical Processing (HSTAP) database written in Go (with C/Rust/Python components). It implements MySQL wire and dialect compatibility while providing Git-style version control operations over database states (zero-copy point-in-time branch, snapshot, merge, pick, and time travel).

### Subsystem Boundaries & Mechanical Layout

```
                  +-------------------------------------------------+
                  |                   MySQL Client                  |
                  +-------------------------------------------------+
                                           | MySQL 3306 Wire Protocol
                                           v
+---------------------------------------------------------------------------------------+
| CN Node (Compute Node - Stateless)                                                    |
|                                                                                       |
|   +-----------------------+     +------------------------+     +-------------------+  |
|   |  Frontend / Protocol  | --> | SQL Parser & Planner   | --> | Pipeline Engine   |  |
|   |  (Session, Auth, Hand)|     | (Binder, Opt, Subexpr) |     | (Batch, Vectors)  |  |
|   +-----------------------+     +------------------------+     +-------------------+  |
|               |                             |                            |            |
|               v                             v                            v            |
|   +--------------------------------------------------------------------------------+  |
|   | Workspace / Catalog Cache / Python UDF Supervisor (Flight RPC)                 |  |
|   +--------------------------------------------------------------------------------+  |
+---------------------------------------------------------------------------------------+
                                           | RPC / Morpc / Logtail
                                           v
+---------------------------------------------------------------------------------------+
| TN Node (Transaction Node / TAE - Transaction & Analytical Engine)                    |
|                                                                                       |
|   +-----------------------+     +------------------------+     +-------------------+  |
|   | Catalog & Logtail Mgr |     | Multi-Version Concurrency|     | Merge Scheduler   |  |
|   | (Table/DB metadata)   |     | Control (TAE Txn Engine)|     | (Coalescing Wake) |  |
|   +-----------------------+     +------------------------+     +-------------------+  |
|               \                             |                            /            |
|                \                            |                           /             |
|                 +---------------------------+--------------------------+              |
|                                             |                                         |
|                                             v                                         |
|                                 +-----------------------+                             |
|                                 | FS / ObjectIO Writer  |                             |
|                                 +-----------------------+                             |
+---------------------------------------------------------------------------------------+
                     |                                       |
                     v                                       v
        +-------------------------+             +-------------------------+
        | Log Service (Log Nodes) |             | Shared Object Storage   |
        | Dragonboat Raft WAL     |             | S3 / MinIO / HDFS / FS  |
        +-------------------------+             +-------------------------+
```

1. **Compute Nodes (CN)**: Stateless query execution instances. CN parses SQL, validates schema invariants, applies cost-based and heuristic optimizations (subexpression elimination, pushdowns), evaluates vectorized batch pipelines, and runs in-process or out-of-process Python UDF Flight workers.
2. **Transaction Node (TN) / TAE Engine**: Single-writer or sharded-writer state coordinator responsible for catalog management, transaction serializability, logtail generation, and background object lifecycle management (compaction and object merging).
3. **Log Service (Log Node)**: High-throughput replicated write-ahead log powered by the Dragonboat Raft implementation. TN commits transactions by publishing entry mutations through Raft before acking clients.
4. **Shared Object Storage (ObjectIO)**: S3-compatible shared persistence backing data blocks, tombstones, Bloom filters, and zone maps.

---

## 2. Net-New Universal Engineering Rules (Candidates for Master Brain)

### 1. Catalog Lock Isolation via Coalesced Asynchronous Signaling
**RULE**:
When an internal subsystem (e.g., catalog, lock manager, memory registry) holds critical data structure locks during transaction commit, rollback, or object publication, it **MUST NOT** synchronously push notifications into bounded channels consumed by background work schedulers. It **MUST** mutate an atomically/mutex-protected aggregation struct (such as coalesced pending counts) and trigger an unblocking, non-blocking single-capacity wake signal (`select { case wake <- struct{}{}: default: }`).

**WHY**:
Synchronous or bounded channel sends under catalog or table locks cause transitive deadlocks:
1. Thread A holds Catalog Write Lock $\rightarrow$ attempts send to full `msgChan` (blocked on Scheduler).
2. Scheduler loop processing `msgChan` $\rightarrow$ requires Catalog Read Lock to inspect table metadata $\rightarrow$ **Deadlock**.
3. Dropping table operations concurrently causes abandoned objects or resurrected operations if uncommitted/rolled-back table IDs are not explicitly pruned from the aggregation map before dispatch.

**WHEN TO APPLY**:
Apply in multi-threaded storage engines, transaction coordinators, and event-driven schedulers where metadata modifications trigger background tasks (compaction, garbage collection, merge, flush) and background processors must query catalog metadata.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Package merge: Non-blocking coalesced notification with terminal rollback reclamation

type pendingObjectOps struct {
	table catalog.MergeTable
	count int
}

type MergeScheduler struct {
	objectOpsMu      sync.Mutex
	pendingObjectOps map[uint64]pendingObjectOps
	objectWake       chan struct{} // Capacity must be exactly 1
	msgChan          chan *MMsg
}

func (s *MergeScheduler) OnCreateNonAppendObject(table catalog.MergeTable) {
	// Guard against rolled back tables immediately
	if table.IsCreateRolledBack() {
		return
	}

	s.objectOpsMu.Lock()
	if s.pendingObjectOps == nil {
		s.pendingObjectOps = make(map[uint64]pendingObjectOps)
	}
	pending := s.pendingObjectOps[table.ID()]
	pending.table = table
	pending.count++
	s.pendingObjectOps[table.ID()] = pending
	s.objectOpsMu.Unlock()

	// Capacity-1 non-blocking wake: Coalesces N object events into 1 scheduler wake-up
	select {
	case s.objectWake <- struct{}{}:
	default:
	}
}

func (s *MergeScheduler) OnCreateTableRollback(table catalog.MergeTable) {
	s.objectOpsMu.Lock()
	delete(s.pendingObjectOps, table.ID())
	s.objectOpsMu.Unlock()

	// Wake scheduler to ensure in-flight loops do not process stale references
	select {
	case s.objectWake <- struct{}{}:
	default:
	}
}

func (s *MergeScheduler) drainPendingObjectOps() {
	s.objectOpsMu.Lock()
	if len(s.pendingObjectOps) == 0 {
		s.objectOpsMu.Unlock()
		return
	}
	snapshot := s.pendingObjectOps
	s.pendingObjectOps = make(map[uint64]pendingObjectOps)
	s.objectOpsMu.Unlock()

	for tableID, pending := range snapshot {
		// Recheck terminal state under lock or via immutable flag
		if pending.table.IsCreateRolledBack() {
			continue
		}
		s.handleObjectOpsN(pending.table, pending.count)
	}
}
```

**NEGATIVE CONSTRAINT**:
```go
// ANTI-PATTERN: Direct synchronous or bounded channel push inside metadata critical section
func (s *MergeScheduler) BadOnCreateObject(table catalog.MergeTable) {
	// If msgChan fills (e.g. 4096 capacity exhausted under high ingest),
	// this blocks holding the Catalog Table Lock.
	// Scheduler cannot drain msgChan because its worker needs the Catalog Lock -> SYSTEM HALT.
	s.msgChan <- &MMsg{Kind: MMsgKindTableChange, Table: table}
}
```

**VERIFICATION METHOD**:
Verify using a concurrent stress harness running with Go's race detector (`go test -race -count=1`):
1. Spawn 64 concurrent goroutines creating objects in uncommitted transactions while exhausting the scheduler queue.
2. Induce concurrent `PrepareRollback` invocations.
3. Assert that zero goroutines block longer than 100ms and no rolled-back table operations survive in `pendingObjectOps`.

---

### 2. Base Class Construction Inversion Guard for RPC Handlers
**RULE**:
When inheriting from an RPC or network server base class (such as Apache Arrow Flight, gRPC, or an HTTP server framework), the subclass **MUST NOT** invoke `super().__init__()` or network listener activation until **ALL** local subclass properties, locks, threading events, and terminal data structures are completely allocated and initialized.

**WHY**:
Network listeners and multi-threaded RPC engines (like Arrow Flight) bind endpoints and can immediately process inbound requests or connection handshakes from concurrent clients or supervision probes. If a request (`do_action`, `do_get`, `exchange`) arrives while `super().__init__()` has started listening but subclass state (e.g., `self._shutdown_event`, `self._active`, `self._lock`) is still unassigned, incoming threads hit `AttributeError: 'Server' object has no attribute '...'`, causing supervisor process crashes or dropped client connections.

**WHEN TO APPLY**:
Apply in any hybrid/polyglot runtime or RPC server extension (Python Arrow Flight servers, Java Netty handlers, C++ gRPC service implementations) where the parent class constructor binds or activates the underlying socket/event loop.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
# Safe: Defer RPC base engine activation until entire subclass state exists
class RoutineFlightServer(flight.FlightServerBase):
    def __init__(self, location: str, lease_epoch: int):
        # 1. Parameter sanity boundary
        if isinstance(lease_epoch, bool) or not isinstance(lease_epoch, int) or lease_epoch <= 0:
            raise ValueError("PROTOCOL: invalid worker lease epoch")

        # 2. Local thread synchronization & structures initialized FIRST
        self._lock = threading.RLock()
        self._active: Dict[tuple, _InvocationState] = {}
        self._terminal: OrderedDict[tuple, _TerminalRecord] = OrderedDict()
        self._shutdown_event = threading.Event()
        self._lease_epoch = lease_epoch

        # 3. Base class activation deferred to isolated explicit method
        self._activate_flight_server(location)

    def _activate_flight_server(self, location: str):
        # Base constructor starts the network listener and handles incoming actions
        super().__init__(location)

    def do_action(self, context, action):
        # Safe: self._shutdown_event and self._lock are guaranteed to exist
        if self._shutdown_event.is_set():
            raise flight.FlightCancelledError("Server shutting down")
        ...
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Activating base class before subclass initialization
class BrokenFlightServer(flight.FlightServerBase):
    def __init__(self, location: str):
        super().__init__(location) # <-- OPENS SOCKET HERE
        
        # Inbound RPC hits do_action concurrently right now!
        # Result: AttributeError: 'BrokenFlightServer' object has no attribute '_shutdown_event'
        time.sleep(0.001) # Simulates arbitrary thread preemption
        self._shutdown_event = threading.Event()
```

**VERIFICATION METHOD**:
Intercept the private activation method `_activate_flight_server` via unit mock, dispatch a real `do_action` directly against the un-activated server instance, and assert that all internal members are non-null and responsive without throwing `AttributeError`.

---

### 3. Aggregation Subtree Optimization Barrier: No Plan-Level Splitting
**RULE**:
When optimizing aggregate functions (such as `AVG(x)` which internally requires $\sum(x)$ and $\text{Count}(x)$), the query planner **MUST NOT** decompose the aggregate node into separate relational plan operators ($\sum$, $\text{Count}$, and arithmetic division expressions) if the physical execution operator already computes both statistics in a single pass. Subexpression sharing and intermediate reuse **MUST** remain encapsulated inside the vector aggregate operator engine.

**WHY**:
Decomposing `AVG(x)` into `SUM(x) / COUNT(x)` in the logical/physical planner causes massive structural regressions:
1. **Join Amplification**: If placed above a join (e.g. `CROSS JOIN`), the finalizer division runs once per joined row rather than once per aggregation bucket.
2. **Pruning Defeat**: A query requesting only `AVG` or projecting outer expressions loses pruning invariants, computing redundant sum/count pipelines when downstream consumers require single scalar results.
3. **Double Accumulation vs Single Accumulation**: True performance gains in benchmarks like TPC-H Q1 come from avoiding calculating `AVG(l_quantity)` and `SUM(l_quantity)` across two distinct memory sweeps. Decomposing in the plan forces separate operator tracking rather than sharing the memory vector inside the accumulator.

**WHEN TO APPLY**:
Query optimizers, vectorized SQL execution engines, and analytical projection builders processing aggregate algebraic rewrites.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Correct: Keep aggregate intact in plan; share common argument subexpressions inside colexec
type GroupOperator struct {
	Aggregates []AggregationDef
	SharedMemo *SubexpressionMemo
}

func (op *GroupOperator) EvaluateBatch(bat *batch.Batch) error {
	// 1. Evaluate shared subexpression trees once per batch (e.g. bounded decimal conversions)
	for _, subexpr := range op.SharedMemo.PlainExpressions {
		if err := subexpr.Eval(bat); err != nil {
			return err
		}
	}

	// 2. Accumulate aggregates in single pass without rewriting AST
	for _, agg := range op.Aggregates {
		// Single sweep computes both sum and count accumulator in the SAME state block
		agg.Accumulate(bat)
	}
	return nil
}
```

**NEGATIVE CONSTRAINT**:
```go
// ANTI-PATTERN: Splitting AVG in planner into SUM, COUNT, and Finalizer Expression
func PlanRewriteAvg(plan *Plan, col Column) PlanNode {
    // WRONG: Pollutes plan tree, causes join multiplication, breaks export serializers
    sumNode := NewAggNode(OpSum, col)
    countNode := NewAggNode(OpCount, col)
    divNode := NewBinaryOpNode(OpDiv, sumNode, countNode)
    return divNode
}
```

**VERIFICATION METHOD**:
Run an optimizer unit test comparing plan tree nodes:
Assert that `EXPLAIN SELECT AVG(a), SUM(a) FROM t` outputs exactly two aggregate functions in a single `GROUP` node, and verify via row-execution counters that `AVG`'s division is invoked strictly equal to the number of grouped output tuples.

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: TAE Merge Scheduler Deadlock via Catalog Lock Inversion (BUG-MERGE-DEADLOCK-01)
- **Context**: `pkg/vm/engine/tae/db/merge/scheduler.go`, `pkg/vm/engine/tae/catalog/table.go`
- **What Was Expected**: Non-appendable object creation notifications from transactions (`OnCreateNonAppendObject`) must alert the background merge scheduler without blocking transaction commits.
- **What Actually Happened**: The merge scheduler's `msgChan` had a bounded buffer of 4096 elements. Under bulk ingestion, `msgChan` became full. Transactions creating non-appendable objects held the catalog table write lock and executed `OnCreateNonAppendObject`, blocking on `msgChan <- msg`. Concurrently, the Merge Scheduler main loop was processing an existing message that required acquiring the catalog read lock. This formed an unrecoverable circular wait deadlock.
- **Evidence in Repo**: Commit `a0ed976e`, PR #33909, Issue #33893, `pkg/vm/engine/tae/db/merge/object_notification_test.go`.
- **Root Cause**: Bounded synchronous communication (`chan *MMsg, 4096`) was used across an architectural lock boundary where callers held catalog write locks. Furthermore, rolled back uncommitted tables left orphaned entries in the scheduler.
- **Remediation Code Diff**:
```go
// File: pkg/vm/engine/tae/db/merge/scheduler.go
- func (a *MergeScheduler) OnCreateNonAppendObject(table catalog.MergeTable) {
- 	a.sendMsgForGeneration(a.generation.Load(), &MMsg{
- 		Kind: MMsgKindTableChange,
- 		Value: MMsgTableChange{
- 			Table:     table,
- 			ObjChange: true,
- 		},
- 	})
- }
+ func (a *MergeScheduler) OnCreateNonAppendObject(table catalog.MergeTable) {
+ 	if table.IsCreateRolledBack() {
+ 		return
+ 	}
+ 	a.objectOpsMu.Lock()
+ 	if a.pendingObjectOps == nil {
+ 		a.pendingObjectOps = make(map[uint64]pendingObjectOps)
+ 	}
+ 	pending := a.pendingObjectOps[table.ID()]
+ 	pending.table = table
+ 	pending.count++
+ 	a.pendingObjectOps[table.ID()] = pending
+ 	a.objectOpsMu.Unlock()
+ 
+ 	select {
+ 	case a.objectWake <- struct{}{}:
+ 	default:
+ 	}
+ }
```
- **Lesson**: Subsystems holding internal data structure locks must decouple notification from processing using unbounded internal state structures protected by local mutexes and wake workers via non-blocking capacity-1 channels.

---

### Incident 2: MySQL Wire Protocol Incompatibility on Duplicate Primary Keys (BUG-PLAN-WIRE-02)
- **Context**: `pkg/sql/plan/build_ddl.go`, `pkg/tests/sqlintegration/ddl_test.go`
- **What Was Expected**: Executing `CREATE TABLE t (a INT PRIMARY KEY, b INT PRIMARY KEY)` must return MySQL protocol error `ER_MULTIPLE_PRI_KEY` (Error Code 1068, SQLState "42000").
- **What Actually Happened**: The planner rejected the statement with internal generic MatrixOne error code `20301` (`moerr.NewInvalidInput(...)`). Standard MySQL drivers, ORMs, and migration frameworks expecting error code 1068 failed to identify the error correctly and treated it as an unrecoverable protocol crash.
- **Evidence in Repo**: Commit `9c49677d`, PR #33795, Issue #33363.
- **Root Cause**: Hardcoded generic validation strings instead of domain-specific dialect error constants in both the column-definition iteration branch and the index-definition matching branch.
- **Remediation Code Diff**:
```go
// File: pkg/sql/plan/build_ddl.go
@@ -4030,7 +4030,7 @@ func buildTableDefs(stmt *tree.CreateTable, ctx CompilerContext, createTable *pl
 			if len(pks) > 0 {
 				if len(primaryKeys) > 0 {
-					return moerr.NewInvalidInput(ctx.GetContext(), "more than one primary key defined")
+					return moerr.NewErrMultiplePriKey(ctx.GetContext())
 				}
 				primaryKeys = pks
 			}
@@ -4200,7 +4200,7 @@ func buildTableDefs(stmt *tree.CreateTable, ctx CompilerContext, createTable *pl
 		case *tree.PrimaryKeyIndex:
 			if len(primaryKeys) > 0 {
-				return moerr.NewInvalidInput(ctx.GetContext(), "more than one primary key defined")
+				return moerr.NewErrMultiplePriKey(ctx.GetContext())
 			}
```
- **Lesson**: Wire-compatible database engines must systematically map grammar and semantic failures to specific dialect error numbers and SQLState codes rather than generic invalid-argument exceptions.

---

### Incident 3: Python Worker Race Condition During Flight Server Activation (BUG-UDF-RACE-03)
- **Context**: `pkg/udf/python/worker/worker.py`, `pkg/udf/python/worker/test_worker.py`
- **What Was Expected**: Starting the Python UDF worker process must initialize all internal synchronization events before the worker begins accepting gRPC Flight RPC calls.
- **What Actually Happened**: `RoutineFlightServer` called `super().__init__(location)` at the very beginning of its constructor. Because PyArrow's `FlightServerBase` binds the port and initializes network listener threads during its initialization, health check or capability RPCs (`GetPythonCapabilities`) arriving immediately encountered an incomplete Python object missing `self._shutdown_event` and `self._lock`, throwing fatal `AttributeError` exceptions.
- **Evidence in Repo**: Commit `82a1bc5f`, PR #33914, Issue #33842.
- **Root Cause**: Object-oriented initialization ordering flaw: external network service was activated before local subclass invariant properties were set up.
- **Remediation Code Diff**:
```python
# File: pkg/udf/python/worker/worker.py
@@ -3252,7 +3252,6 @@ def __init__(
     ):
         if isinstance(lease_epoch, bool) or not isinstance(lease_epoch, int) or lease_epoch <= 0:
             raise ValueError("PROTOCOL: invalid worker lease epoch")
-        super().__init__(location)
         self._lock = threading.RLock()
         self._active: Dict[tuple, _InvocationState] = {}
         self._terminal: OrderedDict[tuple, _TerminalRecord] = OrderedDict()
@@ -3291,6 +3290,12 @@ def __init__(
         # and ACK waits have an independent cancellation source during a
         # graceful worker shutdown.
         self._shutdown_event = threading.Event()
+        # The Flight base constructor can accept RPCs before serve() blocks.
+        # Activate it only after every subclass field used by an action exists.
+        self._activate_flight_server(location)
+
+    def _activate_flight_server(self, location):
+        super().__init__(location)
```
- **Lesson**: Network endpoints and service ports must be opened strictly as the final step of service construction, after all memory structures and synchronization primitives are operational.

---

### Incident 4: Premature Plan-Level Aggregate Decomposition (BUG-PLAN-REVERT-04)
- **Context**: `pkg/sql/plan/`, PR #33933, PR #30838.
- **What Was Expected**: Optimize TPC-H Q1 query performance where `SUM(l_quantity)` and `AVG(l_quantity)` co-exist by avoiding redundant column reads.
- **What Actually Happened**: PR `051440d09f` split `AVG(col)` in the query planner into `SUM`, `COUNT`, and an internal arithmetic finalizer `_avg_from_sum`. This caused catastrophic query plan regressions: in cross-join queries, finalizer division ran once per cross-joined row rather than once per aggregation group; subqueries with projected AVGs suffered from disabled projection pruning.
- **Evidence in Repo**: PR #33933 Revert commit, Issue #30838.
- **Root Cause**: Violating separation of concerns: moving vector engine execution optimizations into the AST planner instead of keeping `AVG` atomic in the plan and performing common subexpression elimination inside the execution pipeline operator (`pkg/sql/colexec/evalExpressionShare.go`).
- **Remediation Code Diff**:
```go
// Reverted the entire plan-level split:
- PlanNode: SplitAvgToSumCount(expr)
+ // Retain AVG as atomic operator in Planner; 
+ // Implement CSE (Common Subexpression Elimination) inside vector evaluator
+ pkg/sql/colexec/evalExpressionShare.go: PlainExpressionFunction memo matching
```
- **Lesson**: Logical AST planners must retain high-level semantic domain operations intact; intermediate multi-accumulator sharing must be implemented inside physical vector operators.

---

### Incident 5: Implicit Transaction Pollution in Client Pool Connections (BUG-CLIENT-TXN-05)
- **Context**: `clients/python/matrixone/_utils.py`
- **What Was Expected**: DDL and Data Branch operations (`TRUNCATE`, `ALTER TABLE`, `DATA BRANCH MERGE`, `DATA BRANCH PICK`) must execute in autocommit mode because the storage engine rejects them inside active multi-statement transactions.
- **What Actually Happened**: SQLAlchemy client pools use `autocommit=False` by default. When developers ran `client.execute("DATA BRANCH MERGE ...")`, SQLAlchemy placed the statement inside an implicit uncommitted transaction block. The server rejected the statement with `DATA BRANCH MERGE/PICK is not supported in transactions`.
- **Evidence in Repo**: `clients/python/matrixone/_utils.py:is_non_transactional_statement`.
- **Root Cause**: Database dialect drivers cannot assume raw text inputs are transactional; client pools must classify SQL statements using lexical lookahead to enforce connection-level autocommit switching.
- **Remediation Code Diff**:
```python
# File: clients/python/matrixone/_utils.py
+ def is_non_transactional_statement(sql: Optional[str]) -> bool:
+     """Scans first 3 non-comment words without regex backtracking."""
+     pos = 0
+     words = []
+     for _ in range(3):
+         pos = _skip_space_and_comments(sql, pos)
+         word, pos = _read_word(sql, pos)
+         if not word:
+             break
+         words.append(word.lower())
+     return (
+         bool(words)
+         and words[0] == 'truncate'
+         or len(words) >= 2
+         and words[:2] == ['alter', 'table']
+         or len(words) >= 3
+         and words[:2] == ['data', 'branch']
+         and words[2] in ('merge', 'pick')
+     )
```
- **Lesson**: When client abstraction layers manage database connection pooling, they must provide non-backtracking lexical scanners to route non-transactional DDL/branching statements outside implicit transactional contexts.

---

## 4. Microscopic Code-Level Invariants

### 1. Micro-Syntax & Token-Level Precision
- **SQL Lexer Word Separation vs Comments**: In `clients/python/matrixone/_utils.py`, comment parsing strictly avoids regular expressions to eliminate ReDoS (Regular Expression Denial of Service) risks.
  - `--` is recognized as a line comment **only** if followed immediately by whitespace or an end-of-line: `pos + 2 == n or sql[pos + 2].isspace()`. A query containing `--foo` is recognized as an identifier or operator, not a comment.
  - Executable comments `/*!50001 ... */` must be transparently traversed: the parser consumes the prefix and skips the 5-digit version tag (`sql[pos : pos + 5].isdigit()`), parsing internal keywords while ignoring inert `/* ... */` blocks.
- **Falsy/Type Boundary in Integers**: In Python client argument checks:
  ```python
  # CORRECT: Explicitly check for bool since bool is a subclass of int in Python
  if isinstance(lease_epoch, bool) or not isinstance(lease_epoch, int) or lease_epoch <= 0:
      raise ValueError("PROTOCOL: invalid worker lease epoch")
  ```
  Using `if not lease_epoch:` is incorrect because it allows `lease_epoch = False` (which passes `isinstance(False, int)`) and rejects `0` with the wrong error type.

### 2. Infinite Loop & Recursion Guards
- **Scheduler Priority Queue Invariants**: In `pkg/vm/engine/tae/db/merge/scheduler.go`, the main event loop implements a non-starving select block over `vacuumCheckTicker`, `objectWake`, and `msgChan`. To avoid spinning on zero-duration tickers or rapid wakes:
  - `objectWake` channel capacity is strictly `1`.
  - At the head of every iteration, `drainPendingObjectOps()` completely unloads the map into a local slice before processing:
  ```go
  s.objectOpsMu.Lock()
  snapshot := s.pendingObjectOps
  s.pendingObjectOps = make(map[uint64]pendingObjectOps)
  s.objectOpsMu.Unlock()
  ```
  This guarantees that new arrivals during the drain do not cause an infinite loop within a single loop iteration.

### 3. UI & UX / Client Connection Micro-Mechanics
- **Connection Invalidation vs Disposal Order**: When an unrecoverable connection failure occurs in `clients/python/matrixone/_utils.py:discard_unrestored_connection`, calling `conn.invalidate()` directly can trigger SQLAlchemy event listeners that attempt pool recovery IO on a dead socket.
  - The invariant order is:
    1. Extract underlying DBAPI handle: `raw = getattr(proxy, "dbapi_connection", None)`
    2. Detach from pool: `conn.detach()`
    3. Terminate raw driver connection: `conn.dialect.do_terminate(raw)`
    4. Mark invalidated: `conn.invalidate()`

### 4. Backend Concurrency & Memory Safety
- **Bounded Diagnostic Window & Process Shutdown Order**: In `cmd/mo-service/lifecycle.go`, service termination enforces a strict dependency DAG with distinct timeouts:
  ```go
  phases := []struct {
      role    serviceRole
      timeout time.Duration
  }{
      {serviceRoleProxy,  time.Minute},     // 1. Cut off client entry
      {serviceRoleCN,     time.Minute},     // 2. Complete in-flight queries
      {serviceRolePython, time.Minute},     // 3. Terminate UDF workers
      {serviceRoleTN,     4 * time.Minute}, // 4. Flush WAL, checkpoint TAE
      {serviceRoleLog,    time.Minute},     // 5. Shutdown Raft consensus
  }
  ```
  **Invariant**: If any phase fails or times out, subsequent teardowns **MUST NOT** proceed cleanly. The supervisor invokes fail-stop (`shutdownAfterFatal`) to force Raft and TAE to recover via WAL replay rather than persisting corrupted checkpoint state.

### 5. Defect & Error Prevention ("Galti Pakadna")
- **Bounded File Read Buffer Allocations**: In `optools/tpch_compare/engine.go`, scanning CSV rows uses `bufio.NewScanner` with bounded buffers:
  ```go
  s := bufio.NewScanner(f)
  s.Buffer(make([]byte, 64<<10), 1<<20) // max token 1MB
  ```
  Unbounded scanners default to a maximum token size of 64KB, which causes silent failures with `bufio.ErrTooLong` when reading large database schema dumps or wide TPC-H string records.

---

## 5. The 9 Deep Learning Dimensions

### Dimension 1: Architecture
MatrixOne isolates compute from storage via an HSTAP architecture:
- **Stateless CN**: Handles parsing, optimization, and vector processing. CN retains a local memory logtail cache, synchronized via RPC streams from TN.
- **Single-Writer / Segmented TN**: Owns transactions, catalog versioning, and commit ordering.
- **Log Service**: Raft-based durable ordering tier (Dragonboat).
- **Object Storage**: S3/MinIO stores immutable columnar files (`objectio`).

### Dimension 2: Core Abstractions
- `catalog.MergeTable`: Trait abstracting table catalog metadata, row counts, and lifecycle state (`HasDropCommitted()`, `IsCreateRolledBack()`).
- `batch.Batch`: Fundamental in-memory data representation containing typed columnar vectors (`vector.Vector`).
- `todoSupporter`: Merge scheduling priority queue item tracking compaction eligibility, due dates, and pending object operations.

### Dimension 3: Error Handling
- **Hierarchical Error Codes**: `moerr` package unifies MatrixOne error codes with MySQL wire protocol error numbers and standard SQLState strings.
- **Fail-Stop on Partial Shutdown**: If TN or Log Service fails to drain during lifecycle termination, shutdown aborts to prevent partial state flushes.

### Dimension 4: Testing
- **Wire Compatibility Verification**: `pkg/tests/sqlintegration/ddl_test.go` spins up real embedded clusters, connects using the native `go-sql-driver/mysql`, and verifies exact wire error codes (`mysql.MySQLError.Number == 1068`).
- **Regression Invariant Shields**: Dedicated tests (`TestObjectOpsCoalescingMatchesLegacy`) verify that new coalescing logic produces identical priority queue timings and counts as legacy blocking logic.

### Dimension 5: Security
- **Loopback Enforcement for Benchmarking**: In `optools/tpch_compare/worker.go`, DSN strings must strictly target numeric loopback (`127.0.0.1:`) to prevent accidental benchmark execution against remote production instances.
- **Non-Backtracking Lexical Security**: String and comment sanitizers avoid regexes to eliminate ReDoS vulnerabilities during statement classification.

### Dimension 6: Performance
- **Coalesced Scheduling**: Replacing 4096-buffered per-object messages with per-table integer counters reduces lock contention and eliminates GC overhead from millions of temporary `MMsg` allocations during bulk loading.
- **Vectorized Arithmetic on Decimals**: In aggregate expressions, bounded decimal multiplications and additions are evaluated directly as `int64` machine words with overflow detection, falling back to multi-precision math only when bounds are exceeded.

### Dimension 7: Deployment
- **Multi-Role Lifecycle Orchestration**: `cmd/mo-service` binary dynamically boots CN, TN, Log, Proxy, or Python UDF roles based on configuration flags, coordinating all roles through `serviceSupervisor`.

### Dimension 8: Agent Patterns
- **Built-in Engineering Skills**: Located under `.agents/skills/` and `.claude/skills/`:
  - `mo-dev`: Standardized operating procedures for batch memory, bitmap memory, and CGO build contracts.
  - `mo-bug-triage`: Automated root cause identification workflows.
  - `mo-self-review`: Concurrency lifecycle checklists and executable defect probes.

### Dimension 9: Data Flow
```
Client SQL
  |
  v (MySQL Wire Protocol)
Frontend / Session
  |
  v
Plan Parser & Optimizer (Subexpression Memo)
  |
  v
Vector Pipeline Engine (Batch / Vector)
  |
  +---> Read Path: Local Logtail Cache + ObjectIO Block Read
  |
  +---> Write Path: Workspace Commits -> TN -> Dragonboat Raft -> Shared Object Storage
```

---

## 6. The 8 Learning Extraction Artifacts

### 1. Pattern: Coalesced Non-Blocking Event Notification
```go
type CoalescedNotifier struct {
    mu      sync.Mutex
    pending map[uint64]int
    wake    chan struct{}
}

func (c *CoalescedNotifier) Notify(id uint64) {
    c.mu.Lock()
    c.pending[id]++
    c.mu.Unlock()
    select {
    case c.wake <- struct{}{}:
    default:
    }
}
```

### 2. Rule
**Universal Invariant**: Any subsystem holding metadata locks **MUST NOT** perform blocking operations or bounded channel sends to notify asynchronous background tasks.

### 3. Architecture Principle
**Principle of Separation of Rewrite vs Execution**: Query planners must preserve logical semantic intent; cross-expression multi-accumulator optimizations belong inside physical vectorized operators.

### 4. Failure Mode
**Transitive Deadlock via Channel Buffer

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

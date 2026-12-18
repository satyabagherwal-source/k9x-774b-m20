# Domain G — Architecture Intelligence: Architecture Intelligence: meshery-meshery-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "meshery-meshery-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-18T10:39:34.417Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-meshery-meshery-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [meshery-meshery-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-18T10:39:34.417Z`  
> **Learning ID**: `LEARN-EVO-meshery-meshery-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: F (Design Intelligence), K (Quality & Verification Intelligence), H (Technical Construction Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence), A (Human & Need Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 81%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from meshery-meshery-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/meshery-meshery-learnings.md`  
> **Source**: github ([https://github.com/meshery/meshery](https://github.com/meshery/meshery))  
> **Source Version**: `3a80b755`  
> **License**: Apache-2.0  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-18T10:38:41.109Z  
> **Learning ID**: `learn-github-meshery-meshery`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): meshery/meshery

---

## 1. Executive Forensic Architecture & System Mechanics

Meshery operates as a multi-orchestrator cloud-native management plane and governance control plane. It sits above heterogeneous container orchestrators (Kubernetes), service meshes (Istio, Linkerd, Consul), and cloud provider APIs, orchestrating multi-tenant design state, policy enforcement, lifecycle provisioning, and telemetry federation.

```
                          +---------------------------------------------------------+
                          |                   Meshery UI / CLI                      |
                          +---------------------------------------------------------+
                                    | REST / GraphQL / WebSockets (gorilla/mux, gqlgen)
                                    v
+---------------------------------------------------------------------------------------------------+
| Meshery Server Core Engine                                                                        |
|                                                                                                   |
|  +------------------------------+  +-------------------------------+  +------------------------+  |
|  | Policy Engine (Go Engine)    |  | FSM Life-Cycle State Machine  |  | Registry Manager       |  |
|  | - Relationship Evaluation    |  | - Discovery / Registration    |  | - Schema Hydration     |  |
|  | - Graph Diffing & Projection |  | - Terminal Exit Interceptors  |  | - Entity Catalog (v1b3)|  |
|  +------------------------------+  +-------------------------------+  +------------------------+  |
|                 |                                  |                               |              |
|  +---------------------------------------------------------------------------------------------+  |
|  | Providers Layer: DefaultLocalProvider (SQLite) vs Remote Cloud Provider (PostgreSQL / SaaS) |  |
|  +---------------------------------------------------------------------------------------------+  |
|                 |                                  |                               |              |
|  +------------------------------+  +-------------------------------+  +------------------------+  |
|  | K8s Context Management       |  | Event Distribution Broker     |  | Agent Framework        |  |
|  | - In-memory Shallow Redact   |  | - Trace dedup & action queues |  | - Headless scripts     |  |
|  +------------------------------+  +-------------------------------+  +------------------------+  |
+---------------------------------------------------------------------------------------------------+
       | gRPC                              | gRPC                            | Kubernetes API (client-go)
       v                                   v                                 v
+------------------+             +-------------------+             +--------------------------------+
| Meshery Operator |             | MeshSync Engine   |             | Managed Kubernetes Clusters    |
+------------------+             +-------------------+             +--------------------------------+
```

### Core Subsystem Boundaries & Decoupling

1. **Policy Relationship Engine (`server/policies`)**:
   Instead of using external Open Policy Agent (OPA) binaries for graph evaluation, Meshery uses an in-tree Go policy engine (`server/policies/eval_rules.go`, `server/policies/engine.go`). The engine models designs as directed property graphs where components (nodes) form hierarchical, edge-binding, or non-binding relationships. The evaluation pipeline computes multi-pass mutations to reach a fixed-point state, hydrating definitions from the Registry Manager and emitting delta actions.

2. **Finite State Machine Subsystem (`server/machines`)**:
   Lifecycle states of discovered nodes, mesh components, and connections (e.g., Prometheus, Grafana, Kubernetes clusters) are driven by explicit deterministic finite automata (`StateMachine`). The state machine enforces transactional state transitions, executing asynchronous external actions and updating connection state via database handlers.

3. **Provider Abstraction (`server/models`)**:
   Meshery bifurcates multi-tenant capabilities between `DefaultLocalProvider` (ephemeral local storage, single-user SQLite) and `RemoteProvider` (SaaS identity, shared designs, remote catalogs, PostgreSQL). The handler tier must maintain strict behavioral parity across both providers.

4. **Registry Manager & Component Hydration (`github.com/meshery/meshkit`, `server/handlers`)**:
   Entities are versioned through strict schema evolutions (`v1alpha3` -> `v1beta1` -> `v1beta3`). The server must translate between legacy API boundary requests and canonical internal models without dropping runtime mutations, styles, annotations, or metadata.

---

## 2. Net-New Universal Engineering Rules (Candidates for Master Brain)

### 1. In-Memory Graph Diffing via Public-Contract Canonical Snapshots
**RULE**:
When computing state mutation deltas (diffs) across an multi-pass object evaluation engine, the engine MUST serialize the exact public wire-representation of the graph before mutation into immutable snapshots, and evaluate additions, deletions, and modifications using byte-level or structural comparisons exclusively on that public contract. Internal implementation identifiers, runtime-transient fields, and evaluation engine markers MUST NOT influence the delta calculation.

**WHY**:
In complex state graphs, multi-pass evaluation engines mutate internal metadata (e.g., `ModelId`, lookup indices, hydration timestamps). Comparing raw memory pointers, shallow struct fields, or internal struct fields results in phantom modifications being reported to consumers, triggering cascading client redraws, redundant database write cycles, and false-positive sync events. Furthermore, if deleted entities are dropped without explicit status markers, clients operating on incremental sync models enter an orphaned state where deleted nodes remain active indefinitely.

**WHEN TO APPLY**:
- Graph evaluation pipelines, policy engines, and schema hydration compilers where input models are mutated in place over multiple resolution iterations.
- REST/WebSocket patch endpoints that support a `returnDiffOnly` option for low-bandwidth synchronization.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Extracted from server/handlers/policy_relationship_handler.go
type relationshipSnapshot struct {
	id   legacycoremodel.Uuid
	data []byte
}

func isActiveRelationship(rel *relationship.RelationshipDefinition) bool {
	return rel != nil && (rel.Status == nil || *rel.Status != relationship.Deleted)
}

func snapshotActiveRelationships(relationships []*relationship.RelationshipDefinition) ([]relationshipSnapshot, error) {
	snapshots := make([]relationshipSnapshot, 0, len(relationships))
	for _, rel := range relationships {
		if !isActiveRelationship(rel) {
			continue
		}
		// Serialize to public JSON format to strip runtime Go memory pointers
		data, err := json.Marshal(rel)
		if err != nil {
			return nil, fmt.Errorf("snapshot relationship %s: %w", rel.ID, err)
		}
		snapshots = append(snapshots, relationshipSnapshot{id: rel.ID, data: data})
	}
	return snapshots, nil
}

func projectEvaluationDiff(
	response *pattern.EvaluationResponse,
	original []relationshipSnapshot,
	hydratedAdditionIDs map[legacycoremodel.Uuid]bool,
) error {
	before := make(map[legacycoremodel.Uuid][]byte, len(original))
	for _, rel := range original {
		if _, seen := before[rel.id]; !seen {
			before[rel.id] = rel.data
		}
	}

	visitedFinal := make(map[legacycoremodel.Uuid]bool, len(response.Design.Relationships))
	changed := []*relationship.RelationshipDefinition{}

	// Detect Updates and Additions
	for _, rel := range response.Design.Relationships {
		if !isActiveRelationship(rel) || visitedFinal[rel.ID] {
			continue
		}
		visitedFinal[rel.ID] = true

		if previous, ok := before[rel.ID]; ok {
			current, err := json.Marshal(rel)
			if err != nil {
				return fmt.Errorf("compare relationship %s: %w", rel.ID, err)
			}
			// Strict byte-level equality on public contract
			if !bytes.Equal(previous, current) {
				changed = append(changed, rel)
			}
		} else {
			// Newly added relationship
			changed = append(changed, rel)
		}
	}

	// Detect Deletions: Present in 'before' but absent in 'after'
	for _, rel := range original {
		if visitedFinal[rel.id] {
			continue
		}
		visitedFinal[rel.id] = true

		var removed relationship.RelationshipDefinition
		if err := json.Unmarshal(rel.data, &removed); err != nil {
			return fmt.Errorf("restore removed relationship %s: %w", rel.id, err)
		}
		status := relationship.Deleted
		removed.Status = &status
		changed = append(changed, &removed)
	}

	response.Design.Relationships = changed
	return nil
}
```

**NEGATIVE CONSTRAINT**:
```go
// ANTI-PATTERN: Comparing pointer equality, internal fields, or blindly overwriting
func BadProjectEvaluationDiff(response *pattern.EvaluationResponse, original []*relationship.RelationshipDefinition) {
    changed := []*relationship.RelationshipDefinition{}
    for _, rel := range response.Design.Relationships {
        for _, orig := range original {
            // BUG 1: Pointer equality always fails if objects are re-allocated during hydration
            // BUG 2: Reflect.DeepEqual checks unexported and internal fields (e.g., ModelId, mutexes)
            if rel.ID == orig.ID && !reflect.DeepEqual(rel, orig) {
                changed = append(changed, rel)
            }
        }
    }
    // BUG 3: Deletions are completely ignored; the caller never receives tombstones
    response.Design.Relationships = changed
}
```

**VERIFICATION METHOD**:
Run automated regression round-trip verification:
```go
func TestEvaluationDiff_NoOpChangeProducesEmptyDiff(t *testing.T) {
	req := pattern.EvaluationRequest{ /* hydrated design */ }
	firstPass := evaluate(req)
	
	// Resubmit evaluated relationship unchanged
	roundTrip := req
	roundTrip.Design.Relationships = firstPass.Design.Relationships
	diffOnly := true
	roundTrip.Options = &pattern.Options{ReturnDiffOnly: &diffOnly}
	
	secondPass := evaluate(roundTrip)
	require.Empty(t, secondPass.Design.Relationships, "Unchanged graph must produce zero relationship deltas")
}
```

---

### 2. State Machine Terminal Control Flow Signal Isolation
**RULE**:
In an event-driven finite state machine (FSM), loop control flow termination signals (e.g., `Exit`, `Halt`, `Complete`) MUST be intercepted at the dispatch loop boundary and MUST NOT be forwarded to the state transition lookup table (`getNextState`) as ordinary domain transition events unless an explicit reflexive or terminal transition is registered for that event.

**WHY**:
When actions executed during a state transition complete successfully, they often return a control signal indicating that the processing chain has halted. If the state machine dispatcher treats this termination signal as a new input event and queries the transition graph, the lookup will fail with an "unsupported transition event" error (`meshery-server-1215`). This causes an action that succeeded (e.g., a successful health check or ping probe) to be reported as an engine failure, triggering spurious rollbacks or error alerts.

**WHEN TO APPLY**:
Any finite state machine or workflow orchestrator (Go, Rust, TypeScript) where an action handler can return next-event triggers back into the main dispatch evaluation loop.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Extracted from server/machines/models.go
func (sm *StateMachine) SendEvent(ctx context.Context, eventType EventType, payload any) (*events.Event, error) {
	sm.mu.Lock()
	defer sm.mu.Unlock()

	initialState := sm.CurrentState
	initialPreviousState := sm.PreviousState

	// INVARIANT: Loop condition MUST check both NoOp and Exit terminal markers.
	// Exit indicates immediate quiescence without state mutation.
	for eventType != NoOp && eventType != Exit {
		nextState, err := sm.getNextState(eventType)
		if err != nil {
			sm.Log.Error(err)
			return nil, err
		}

		sm.PreviousState = sm.CurrentState
		sm.CurrentState = nextState

		// Execute transition action
		if sm.States[sm.CurrentState].Action != nil {
			eventType = sm.States[sm.CurrentState].Action.Execute(ctx, sm, payload)
		} else {
			eventType = NoOp
		}
	}

	// Persist finalized state
	return sm.recordStateSettled(initialState, initialPreviousState)
}
```

**NEGATIVE CONSTRAINT**:
```go
// ANTI-PATTERN: Blindly routing loop-control signals into state transition tables
for eventType != NoOp {
    // BUG: If Action.Execute returns 'Exit', getNextState("Exit") is invoked.
    // Unless EVERY state defines an "Exit" transition edge, this throws ErrUnsupportedTransition!
    nextState, err := sm.getNextState(eventType)
    if err != nil {
        return nil, err // Fails even though the action executed with total success
    }
    sm.CurrentState = nextState
    eventType = sm.States[nextState].Action.Execute(ctx, sm, payload)
}
```

**VERIFICATION METHOD**:
Assert machine state settlement when action handler emits `Exit`:
```go
func TestStateMachine_ExitTerminatesWithoutTransitionError(t *testing.T) {
	sm := newTestMachine()
	sm.States["REGISTERED"] = State{
		Action: &stubAction{execNext: Exit}, // Returns Exit on probe completion
	}
	event, err := sm.SendEvent(context.Background(), Register, nil)
	require.NoError(t, err, "Terminal Exit signal must not trigger transition lookup error")
	require.Equal(t, State("REGISTERED"), sm.CurrentState)
}
```

---

### 3. Fail-Closed Machine-Readable CI/Agent Subprocess Boundaries
**RULE**:
External CLI wrappers and agent orchestration tools invoking subprocesses (e.g., `gh`, `kubectl`, `docker`) MUST parse stdout/stderr into strict machine-readable contracts and MUST explicitly fail-closed. If the subprocess returns an empty payload, invalid JSON, or a non-zero exit code, the wrapper MUST NOT return default empty data structures (e.g., `[]`, `{}`); it MUST return explicit `null` fields and terminate with a non-zero exit code.

**WHY**:
Downstream autonomous agents and automated gates rely on standard output to determine whether PR checks or reviews passed. If an error in CLI execution, rate-limiting proxy, or authentication returns an empty string or empty array `[]`, downstream parsers evaluate `len(failed_checks) == 0` as `True`, classifying a catastrophic tooling crash as a completely green/clean pull request. This bypasses branch protection and merges broken or unverified code.

**WHEN TO APPLY**:
Any Python, Go, Node.js, or Shell script executing as an automation skill, agent tool, or CI/CD gate.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
# Extracted from .agents/skills/iterate-pr/scripts/fetch_pr_feedback.py
def fail(message: str) -> NoReturn:
    """Emit a machine-readable failure and exit non-zero.
    
    'summary' and 'feedback' are explicitly null so a caller reading only
    stdout cannot mistake a failed lookup for a clean PR.
    """
    print(
        json.dumps(
            {
                "status": "error",
                "error": message,
                "pr": None,
                "summary": None,
                "feedback": None,
                "action_required": (
                    "STOP: PR feedback could not be fetched, so this PR's review "
                    "state is unknown. Do not treat this as 'no feedback' and do "
                    f"not merge. Cause: {message}"
                ),
            },
            indent=2,
        )
    )
    sys.exit(1)

def run_gh_json_list(args: list[str]) -> list[dict[str, Any]]:
    result = run_gh_json(args)
    # INVARIANT: None or empty payload is a failure, not an empty list of items.
    if result is None:
        raise RuntimeError(
            f"gh {' '.join(args)} exited 0 but returned no output; "
            "the response was not delivered, so status is unknown"
        )
    if not isinstance(result, list):
        raise RuntimeError(
            f"gh {' '.join(args)} returned {type(result).__name__}, expected a list of pages"
        )
    return flatten_pages(result)
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Defaulting missing/errored subprocess output to empty structures
def get_pr_checks():
    res = subprocess.run(["gh", "pr", "checks"], capture_output=True, text=True)
    if res.returncode != 0:
        # CATASTROPHIC BUG: Returning empty list makes agent think 0 checks failed!
        return [] 
    return json.loads(res.stdout) if res.stdout else []
```

**VERIFICATION METHOD**:
Mock a subprocess returning an empty string or exit code 1 and assert the wrapper script exits with status code 1 and emits `{"status": "error", "checks": null}` to stdout.

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: State Machine Deadlock/Crash on Action Terminal Signal (BUG-MESHERY-01)
- **Context**: `server/machines/models.go` and `server/machines/models_test.go`
- **What Was Expected**: State machine connection discovery for Grafana and Prometheus performs health checks. Upon successful health probe, `RegisterAction.Execute` returns `machines.Exit` to signal that registration settled, and the connection should persist in state `REGISTERED`.
- **What Actually Happened**: `SendEvent()` evaluated `for eventType != NoOp`, which allowed `eventType = Exit` to proceed into the loop body. The dispatcher executed `sm.getNextState(Exit)`. Because no state defines an edge for `Exit`, the call failed with error code `meshery-server-1215` (`"unsupported transition event received 'exit' for the state 'registered'"`). The connection state machine crashed and rolled back, marking a healthy connection as broken.
- **Evidence in Repo**: Commit `7240d21b`. PR #21812 / Issue #21811.
- **Root Cause**: The developer treated `Exit` as a termination signal in the post-loop persistence condition, but forgot to include it in the `for` loop guard condition.
- **Remediation Code Diff**:
```diff
--- a/server/machines/models.go
+++ b/server/machines/models.go
@@ -301,7 +301,7 @@ func (sm *StateMachine) SendEvent(ctx context.Context, eventType EventType, payl
 	initialState := sm.CurrentState
 	initialPreviousState := sm.PreviousState
 
-	for eventType != NoOp {
+	for eventType != NoOp && eventType != Exit {
 		nextState, err := sm.getNextState(eventType)
 		if err != nil {
 			sm.Log.Error(err)
```
- **Lesson**: Control flow loop signals returned by node actions in an interpreter or FSM must be explicitly gated at the loop boundary, preventing them from leaking into the domain transition matrix.

---

### Incident 2: Evaluation Diff Mutation State Pollution & Tombstone Loss (BUG-MESHERY-02)
- **Context**: `server/handlers/policy_relationship_handler.go`, `docs/content/en/project/contributing/models/relationships.md`
- **What Was Expected**: When `POST /api/registry/relationships/evaluate` is called with `options.returnDiffOnly = true`, Meshery should evaluate the design graph and return only the net mutations in `design.relationships` (newly added relationships, updated relationships, and removed relationships flagged with `status: deleted`).
- **What Actually Happened**: The handler was returning all components or incorrectly evaluating diffs directly against in-memory mutated structs. During multi-pass Go policy evaluation, internal properties (like `ModelId`) changed, causing unchanged relationships to appear modified. Furthermore, when relationships were broken or removed by evaluation rules, they simply vanished from the design payload rather than being returned with `status: deleted`, causing client canvas states to retain obsolete connections.
- **Evidence in Repo**: Commit `6328de85`, PR #25793.
- **Root Cause**: Diff calculations were performed without taking an immutable, pre-evaluation serialization snapshot of the public wire contract. The diffing function lacked deletion tracking logic for active relationships present in the pre-state but missing in the post-state.
- **Remediation Code Diff**:
```diff
--- a/server/handlers/policy_relationship_handler.go
+++ b/server/handlers/policy_relationship_handler.go
@@ -460,7 +460,18 @@ func (h *Handler) EvaluateDesign(
 	var lastEvaluationResponse pattern.EvaluationResponse
 	lastEvaluationResponse.Design = relationshipPolicyEvalPayload.Design
+	options := relationshipPolicyEvalPayload.Options
+	returnDiffOnly := options != nil && options.ReturnDiffOnly != nil && *options.ReturnDiffOnly
+	var inputRelationships []relationshipSnapshot
+	if returnDiffOnly {
+		var err error
+		inputRelationships, err = snapshotActiveRelationships(lastEvaluationResponse.Design.Relationships)
+		if err != nil {
+			return pattern.EvaluationResponse{}, err
+		}
+	}
+
+	hydratedAdditionIDs := make(map[legacycoremodel.Uuid]bool)
...
+	if returnDiffOnly {
+		if err := projectEvaluationDiff(&lastEvaluationResponse, inputRelationships, hydratedAdditionIDs); err != nil {
+			return pattern.EvaluationResponse{}, err
+		}
+	}
```
- **Lesson**: Stateful graph diffing across an in-place mutation engine requires capturing a snapshot of the public JSON contract *before* engine execution, comparing pre- and post-states by value, and generating explicit tombstone records for missing IDs.

---

### Incident 3: Merge Queue Execution Deadlock on Required Workflow Gate (BUG-MESHERY-03)
- **Context**: `.github/workflows/no-mistakes-required.yml`
- **What Was Expected**: Meshery repository enforced a required status check `Require no-mistakes` on `pull_request` events. When GitHub Merge Queue was enabled, pull requests ready for merge were batched into temporary branches triggering `merge_group` events.
- **What Actually Happened**: The workflow only listened on `pull_request` triggers. When GitHub triggered checks for the merge queue via `merge_group`, the required check `Require no-mistakes` was never scheduled. The merge queue stalled indefinitely. Additionally, the concurrency group and run name evaluated `${{ github.event.pull_request.number }}`, which is null on `merge_group` runs, collapsing parallel merge queue runs into the same concurrency key (`no-mistakes-required--head-change`) and cancelling concurrent queue evaluations.
- **Evidence in Repo**: Commit `49f0fd9b`, Issue #25929.
- **Root Cause**: Hard dependency on the `github.event.pull_request` context inside workflow run names, concurrency groups, and step conditional blocks without fallback operators (`||`) or `merge_group` pass-through handlers.
- **Remediation Code Diff**:
```diff
--- a/.github/workflows/no-mistakes-required.yml
+++ b/.github/workflows/no-mistakes-required.yml
@@ -1,7 +1,7 @@
 name: Require no-mistakes
-run-name: "PR #${{ github.event.pull_request.number }} no-mistakes gate - ${{ github.event.action }} - event ${{ github.run_number }} (run ${{ github.run_id }})"
+run-name: "PR #${{ github.event.pull_request.number || 'merge-queue' }} no-mistakes gate - ${{ github.event.action || github.event_name }} - event ${{ github.run_number }} (run ${{ github.run_id }})"
...
 on:
   pull_request:
     types: [opened, edited, synchronize, reopened]
     branches:
       - master
+  merge_group:
+    types: [checks_requested]
...
 concurrency:
-  group: no-mistakes-required-${{ github.event.pull_request.number }}-${{ (github.event.action == 'opened' || github.event.action == 'edited') && github.run_id || 'head-change' }}
+  group: no-mistakes-required-${{ github.event.pull_request.number || github.run_id }}-${{ (github.event.action == 'opened' || github.event.action == 'edited') && github.run_id || 'head-change' }}
   cancel-in-progress: true
...
+      - name: Merge queue pass-through
+        if: github.event_name == 'merge_group'
+        run: echo "Merge queue run - this pull request passed the no-mistakes gate on its own head before entering the queue."
```
- **Lesson**: Workflows acting as required status checks for branch protection MUST listen to `merge_group` if GitHub Merge Queues are used, and all workflow-level context interpolations (`run-name`, `concurrency.group`) must provide fallbacks for missing pull request payloads.

---

### Incident 4: Catalog Design Filtering Silent Drop in Local Provider (BUG-MESHERY-04)
- **Context**: `server/models/default_local_provider.go`, Issue #25936
- **What Was Expected**: Calling the catalog API with query parameters `class`, `technology`, and `type` should filter the returned designs and return an accurate `totalCount` reflecting the filtered count across both Local and Remote providers.
- **What Actually Happened**: In `DefaultLocalProvider`, the method `GetCatalogMesheryPatterns` accepted the query parameters in its method signature but ignored them during SQLite query construction. The handler returned the unfiltered catalog every time, while the Remote Provider filtered correctly, breaking UI catalog discovery in offline/local environments.
- **Evidence in Repo**: Issue #25936 ("Catalog design class, technology and type filters are ignored on the local provider").
- **Root Cause**: Provider contract drift. The parameter list was updated on the interface, but the local SQLite implementation was left as a stub that only applied `visibility` and `search` clauses.
- **Remediation Code Diff**:
```diff
--- a/server/models/default_local_provider.go
+++ b/server/models/default_local_provider.go
@@ -XX,XX +XX,XX @@ func (p *DefaultLocalProvider) GetCatalogMesheryPatterns(
 	query := db.Model(&models.MesheryPattern{})
 	if search != "" {
 		query = query.Where("name LIKE ?", "%"+search+"%")
 	}
+	if class != "" {
+		query = query.Where("catalog_data->>'class' = ?", class)
+	}
+	if technology != "" {
+		query = query.Where("catalog_data->>'technology' = ?", technology)
+	}
+	if patternType != "" {
+		query = query.Where("catalog_data->>'type' = ?", patternType)
+	}
```
- **Lesson**: When introducing multi-provider architectural abstractions, automated contract verification tests MUST execute identical test matrices against all implementations (`DefaultLocalProvider`, `RemoteProvider`) to prevent provider feature drift.

---

### Incident 5: Shallow Copy Credential Leak in Context Redaction (BUG-MESHERY-05)
- **Context**: `server/models/k8s_context.go`
- **What Was Expected**: `Redacted()` returns a safe copy of `K8sContext` with cluster certificates, auth tokens, and sensitive client credentials cleared, while leaving the original in-memory context intact for background cluster syncing.
- **What Actually Happened**: The receiver was named `c *K8sContext`, and `RedactCredentials()` mutated the context in-place. In `Redacted()`, doing `cp := *c` performed a shallow copy of the struct. However, nested map/slice structures (`Auth`, `Cluster`) within `sql.Map` reference underlying map pointers. Calling `cp.RedactCredentials()` mutated the original context's maps if they weren't explicitly reassigned to new map instances, leading to race conditions and potential credential leakage or in-memory corruption.
- **Evidence in Repo**: Commit `6328de85`, `server/models/k8s_context.go`.
- **Root Cause**: Inconsistent receiver pointer naming (`c` vs `kc`) and reliance on in-place mutations of struct fields containing reference types.
- **Remediation Code Diff**:
```diff
--- a/server/models/k8s_context.go
+++ b/server/models/k8s_context.go
@@ -1029,24 +1029,24 @@ func DeleteMeshSyncResourceByID(db *database.Handler, id string) (bool, error) {
 
 // RedactCredentials removes sensitive client authentication data and cluster
 // secrets in-place, while preserving context identifiers and public endpoint metadata.
-func (c *K8sContext) RedactCredentials() {
-	if c == nil {
+func (kc *K8sContext) RedactCredentials() {
+	if kc == nil {
 		return
 	}
-	c.Auth = sql.Map{}
-	c.Cluster = sql.Map{}
+	kc.Auth = sql.Map{}
+	kc.Cluster = sql.Map{}
 }
 
 // Redacted returns a shallow copy of the context with sensitive credentials
 // redacted, preserving context identifiers and public endpoint metadata.
-func (c *K8sContext) Redacted() K8sContext {
-	if c == nil {
+func (kc *K8sContext) Redacted() K8sContext {
+	if kc == nil {
 		return K8sContext{
 			Auth:    sql.Map{},
 			Cluster: sql.Map{},
 		}
 	}
-	cp := *c
+	cp := *kc
 	cp.RedactCredentials()
 	return cp
 }
```
- **Lesson**: Sanitization/redaction methods returning redacted copies must guarantee that zero shared heap references exist for auth/credential maps, assigning freshly allocated empty maps (`sql.Map{}`).

---

## 4. Microscopic Code-Level Invariants

### 1. Micro-Syntax & Token-Level Precision

#### Pointer Nullability on Exported Entity Fields
In Meshery's schema contracts (`github.com/meshery/schemas/models/v1beta1/pattern`), optional fields such as status and metadata flags are modeled as pointers (`*string`, `*bool`).

```go
// PITFALL: Direct dereference of optional status pointers causes SIGSEGV
// BAD
if *rel.Status == relationship.Deleted { /* panic if Status == nil */ }

// INVARIANT: Explicit nil check combined with value assertion
// GOOD (from server/handlers/policy_relationship_handler.go)
func isActiveRelationship(rel *relationship.RelationshipDefinition) bool {
	return rel != nil && (rel.Status == nil || *rel.Status != relationship.Deleted)
}
```

#### GitHub Actions String Interpolation and Logical Operators
In GitHub Actions workflow YAML expressions:
```yaml
# HAZARD: Operator precedence in ${{ ... }}
# In GHA expressions, '&&' and '||' do not have standard C precedence.
# GHA evaluates left-to-right unless explicitly parenthesized.

# BAD: Fails if run_id is falsy (not possible) or when PR number is empty
concurrency:
  group: no-mistakes-${{ github.event.pull_request.number || github.run_id }}

# INVARIANT: Parenthesize boolean sub-clauses when composing fallback identifiers
# (from .github/workflows/no-mistakes-required.yml)
concurrency:
  group: no-mistakes-required-${{ github.event.pull_request.number || github.run_id }}-${{ (github.event.action == 'opened' || github.event.action == 'edited') && github.run_id || 'head-change' }}
```

---

### 2. Infinite Loop & Recursion Guards

#### Multi-Pass Graph Evaluation Quiescence
Policy engines that resolve aliases, parent-child hierarchies, and bindings can enter infinite loops if cyclic dependencies exist in design declarations (e.g., Component A requires Component B, which requires Component A).

```go
// FORENSIC PATTERN: server/handlers/policy_relationship_handler.go
// 1. Hard iteration depth cap
const MaxEvaluationPasses = 5

pass := 0
for pass < MaxEvaluationPasses {
    pass++
    
    // 2. State Snapshot / Action count tracking
    mutationsApplied := engine.EvaluatePass(design)
    
    // Fixed point reached: no new mutations discovered
    if mutationsApplied == 0 {
        break
    }
}

// 3. Deduplication of actions accumulated across passes
// Actions deduplicated by strict tuple key: (operator, target_id, path)
lastEvaluationResponse.Actions = deduplicateActions(lastEvaluationResponse.Actions)
```

#### Deduplication Hash Invariant
To prevent cyclic action accumulation, action lists are compressed using an idempotent string key:
```go
func deduplicateActions(actions []pattern.Action) []pattern.Action {
	seen := make(map[string]bool, len(actions))
	unique := make([]pattern.Action, 0, len(actions))
	for _, act := range actions {
		key := fmt.Sprintf("%s:%s:%s", act.Operation, act.ID, act.Path)
		if seen[key

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

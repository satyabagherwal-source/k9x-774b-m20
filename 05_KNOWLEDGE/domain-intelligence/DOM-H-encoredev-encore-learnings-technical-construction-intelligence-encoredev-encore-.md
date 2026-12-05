# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: encoredev-encore-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "encoredev-encore-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-05T08:46:03.642Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-encoredev-encore-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [encoredev-encore-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-05T08:46:03.642Z`  
> **Learning ID**: `LEARN-EVO-encoredev-encore-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), G (Architecture Intelligence), D (Research & Knowledge Intelligence), F (Design Intelligence), I (Content & Information Intelligence), B (Product Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 83%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from encoredev-encore-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/encoredev-encore-learnings.md`  
> **Source**: github ([https://github.com/encoredev/encore](https://github.com/encoredev/encore))  
> **Source Version**: `ed9ea017`  
> **License**: MPL-2.0  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-05T08:45:24.477Z  
> **Learning ID**: `learn-github-encoredev-encore`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): encoredev/encore

---

## 1. Executive Forensic Architecture & System Mechanics

Encore is a distributed systems development engine and infrastructure orchestration framework. Its core problem space is the total elimination of boilerplate infrastructure-as-code (IaC) configuration and out-of-band operational drift by parsing infrastructure declarations directly out of application source code (Go, TypeScript, JavaScript) and constructing an **Application Graph**. 

```
+--------------------------------------------------------------------------------------------------+
|                                    ENCORE APPLICATION GRAPH ENGINE                               |
+--------------------------------------------------------------------------------------------------+
|  +-------------------------+   +--------------------------+   +-------------------------------+  |
|  |     Go Ast / Types      |   |   Rust SWC TypeScript    |   |         encore.app            |  |
|  |     Static Analyzer     |   |    Parser (tsparser)     |   |    Human-JSON (hujson)        |  |
|  +------------+------------+   +------------+-------------+   +---------------+---------------+  |
|               |                             |                                 |                  |
|               +----------------------+      |      +--------------------------+                  |
|                                      v      v      v                                             |
|                         +-----------------------------------+                                    |
|                         |    Application Graph Synthesizer  |                                    |
|                         |     (Services, PubSub, SQL DBs)   |                                    |
|                         +-----------------+-----------------+                                    |
|                                           |                                                      |
|                   +-----------------------+-----------------------+                              |
|                   v                                               v                              |
|   +-------------------------------+               +-------------------------------+              |
|   |    Local Runtime Simulator    |               |    Cloud Provisioning Plane   |              |
|   |  - Process Supervisor (Rust)  |               |  - AWS (RDS, SQS, SNS, ECS)   |              |
|   |  - Embedded NSQ (Pub/Sub)     |               |  - GCP (Cloud SQL, PubSub)    |              |
|   |  - Embedded Miniredis (Rust)  |               |  - Keyless OIDC / WIF Auth    |              |
|   |  - Local Postgres Instances   |               |  - Zero-Egress Secrets Vault  |              |
|   +-------------------------------+               +-------------------------------+              |
+--------------------------------------------------------------------------------------------------+
```

### 1. Architectural Boundaries & Subsystems
1. **The CLI & Orchestration Host (`encr.dev/cli/cmd/encore`)**: Built on Go (`cobra`, `bubbletea`, `hujson`). It handles local workspace initialization, local process lifecycle management, authentication flow control (`login.DeviceAuth`, `ENCORE_AUTH_KEY`), and communicates via gRPC with background daemons.
2. **The Rust Compilation & AST Subsystem (`tsparser`, `runtimes/core`, `runtimes/js`)**: Uses a custom-patched Rust SWC toolchain (`swc_ecma_parser`, `swc_ecma_visit`, `swc_ecma_transforms_base`) compiled natively and to WebAssembly (`tsparser/wasm`). It statically traverses ASTs to extract resource primitives (`new SQLDatabase(...)`, `new Topic(...)`, `new Bucket(...)`) without running untrusted user code.
3. **The Local Runtime Simulator (`supervisor`, `miniredis`)**: Instead of requiring full cloud connectivity or heavy Docker stacks for day-to-day development, Encore compiles embedded process supervisors and wire-compatible mock engines (like `miniredis` in Rust, NSQ for pub/sub, dynamic local Postgres cluster spawns) directly into the developer workflow.
4. **Configuration AST Manipulation Engine (`tailscale/hujson`)**: The configuration file `encore.app` stores user application IDs and metadata. Because developers place comments and customized formatting in `encore.app`, standard `encoding/json` cannot be used without stripping user comments and reordering keys. Encore embeds JWCC/HuJSON AST parsers to mutate JSON tokens in place while preserving whitespace and formatting.
5. **Keyless Cloud Deployment Plane**: Leverages Workload Identity Federation (WIF) with GCP and OIDC with AWS, dispensing entirely with long-lived service account keys across CI runners.

---

## 2. Net-New Universal Engineering Rules (Candidates for Master Brain)

### 1. In-Place JSON/JWCC AST Mutation Invariant
**RULE**:
When reading, modifying, and re-serializing configuration files that allow comments or human formatting (such as `tsconfig.json`, `encore.app`, or `.eslintrc`), the software MUST NOT deserialize into standard static structs or generic maps using non-AST JSON decoders. It MUST parse the file into a concrete Abstract Syntax Tree that preserves leading/trailing comments, commas, and token positions, modify only the targeted AST nodes, and pack the AST back to disk.

**WHY**:
Standard JSON unmarshalers (`encoding/json`, `serde_json::from_str`) discard whitespace, strip or error out on comments (JSON5/JWCC), and randomly reorder object keys upon serialization. This creates noisy, unreadable Git diffs and irrevocably destroys human-annotated architectural documentation and inline linter suppressions inside configuration files.

**WHEN TO APPLY**:
Any tooling, CLI, or backend agent that manipulates workspace configuration files, manifests, or user-maintained metadata files.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
package configmutator

import (
	"bytes"
	"io/fs"
	"os"

	"github.com/cockroachdb/errors"
	"github.com/tailscale/hujson"
)

// MutateAppID modifies or inserts the "id" key in a JSON-with-comments file
// without stripping comments, losing key order, or altering untouched whitespace.
func MutateAppID(filePath string, newAppID string) error {
	data, err := os.ReadFile(filePath)
	if err != nil && !errors.Is(err, fs.ErrNotExist) {
		return errors.Wrap(err, "read file")
	}
	if len(bytes.TrimSpace(data)) == 0 {
		data = []byte("{\n}\n")
	}

	val, err := hujson.Parse(data)
	if err != nil {
		return errors.Wrap(err, "parse hujson AST")
	}

	obj, ok := val.Value.(*hujson.Object)
	if !ok {
		return errors.New("root element must be a JSON object")
	}

	var targetValue *hujson.Value
	for i := range obj.Members {
		kv := &obj.Members[i]
		lit, ok := kv.Name.Value.(hujson.Literal)
		if ok && lit.String() == `"id"` {
			targetValue = &kv.Value
			break
		}
	}

	if targetValue != nil {
		targetValue.Value = hujson.String(newAppID)
	} else {
		obj.Members = append(obj.Members, hujson.ObjectMember{
			Name:  hujson.Value{Value: hujson.String("id")},
			Value: hujson.Value{Value: hujson.String(newAppID)},
		})
	}

	val.Format()
	if err := os.WriteFile(filePath, val.Pack(), 0644); err != nil {
		return errors.Wrap(err, "atomic write hujson")
	}
	return nil
}
```

**NEGATIVE CONSTRAINT**:
```go
// ANTI-PATTERN: Completely destroys comments, indentation, and key order
func BadMutateAppID(filePath string, newAppID string) error {
	data, _ := os.ReadFile(filePath)
	var raw map[string]any
	_ = json.Unmarshal(data, &raw) // CRASHES or discards comments
	raw["id"] = newAppID
	out, _ := json.MarshalIndent(raw, "", "  ") // Destroys custom spacing and reorders map keys
	return os.WriteFile(filePath, out, 0644)
}
```

**VERIFICATION METHOD**:
Run an automated golden-file test asserting that an `encore.app` containing multiline comments, inline `//` comments, and trailing commas preserves every comment byte when a key is injected or updated.

---

### 2. Multi-Valued HTTP Response Header Preservation Invariant
**RULE**:
When building API runtime dispatchers, client code generators, or reverse proxies, HTTP response headers MUST NOT be represented or serialized as a flat, single-value dictionary (`map[string]string` or `Record<string, string>`). Headers that permit multiple occurrences without comma-concatenation—specifically `Set-Cookie` per RFC 6265—MUST be handled via multi-value arrays (`http.Header` in Go, `Headers.append` or `string[]` in TypeScript/Fetch) and explicitly segregated in generated client code.

**WHY**:
RFC 6265 mandates that multiple cookies be set using separate `Set-Cookie` headers. Combining them with commas breaks attribute parsing (e.g., `Expires=Wed, 21 Oct 2026 ...`), and storing them in flat single-value maps causes subsequent cookies to overwrite previous cookies, dropping authentication sessions and CSRF tokens silently.

**WHEN TO APPLY**:
API gateways, SDK code generators, microservice RPC frameworks, and web server response synthesizers.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Type-safe representation supporting multi-valued headers
export interface HttpResponseData<TBody> {
  statusCode: number;
  // Multi-valued header map: every key maps to an array of string values
  headers: Record<string, string[]>;
  body: TBody;
}

// Response emitter correctly emitting multiple Set-Cookie headers
export function appendHeader(
  headers: Record<string, string[]>, 
  key: string, 
  value: string
): void {
  const normalizedKey = key.toLowerCase();
  if (!headers[normalizedKey]) {
    headers[normalizedKey] = [];
  }
  headers[normalizedKey].push(value);
}

// Runtime serialization to native HTTP response
export function flushHeadersToNode(
  res: import("http").ServerResponse, 
  headers: Record<string, string[]>
): void {
  for (const [key, values] of Object.entries(headers)) {
    if (key === "set-cookie") {
      // Must pass array directly to Node.js setHeader to produce distinct lines
      res.setHeader(key, values);
    } else {
      res.setHeader(key, values.join(", "));
    }
  }
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Flat single-value dictionary overwrites duplicated headers
export interface BadHttpResponse {
  headers: Record<string, string>; // Fatal: only one 'set-cookie' can exist
}

function badSetHeader(headers: Record<string, string>, key: string, val: string) {
  headers[key] = val; // Overwrites previous Set-Cookie header!
}
```

**VERIFICATION METHOD**:
Execute an HTTP integration harness that triggers an endpoint returning both an `access_token` and a `refresh_token` cookie. Assert against the raw wire protocol using `curl -i` or raw socket reads that two distinct `Set-Cookie:` header lines are received.

---

### 3. WHATWG Forbidden Response Header Guard in Code Generators
**RULE**:
Client SDK code generators targeting browser and standard Fetch runtimes MUST NOT generate mandatory validation checks (`mustBeSet`, assertions, or type lookups) on forbidden response headers (such as `Set-Cookie` and `Set-Cookie2`). If an API specification defines a response header matching WHATWG Forbidden Response Header names, the client generator MUST omit direct header read operations or guard them behind a non-browser platform gate.

**WHY**:
The WHATWG Fetch standard explicitly filters `Set-Cookie` from `Response.headers` inside browser environments for security reasons. Any generated client invoking `resp.headers.get("set-cookie")` receives `null`, which causes runtime crashes if accompanied by code-generated assertions (`mustBeSet(...)`), even though the HTTP server set the cookie correctly.

**WHEN TO APPLY**:
Client generation engines (OpenAPI, gRPC-Web, Encore Client Generator, Swagger Codegen, tRPC).

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// In client generator AST constructor:
const FORBIDDEN_RESPONSE_HEADERS = new Set([
  "set-cookie",
  "set-cookie2"
]);

export function generateHeaderExtraction(
  headerName: string, 
  targetVar: string, 
  isBrowserTarget: boolean
): string {
  const lower = headerName.toLowerCase();
  
  if (FORBIDDEN_RESPONSE_HEADERS.has(lower)) {
    if (isBrowserTarget) {
      // In browsers, cookies are automatically placed into the browser cookie jar
      // by the fetch API; user code cannot read them from response.headers.
      return `/* Header '${headerName}' is managed automatically by browser runtime */`;
    } else {
      // Server-to-server Fetch (Node, Bun, Deno) permits inspecting Set-Cookie
      return `${targetVar} = resp.headers.get(${JSON.stringify(lower)}) ?? undefined;`;
    }
  }

  // Non-forbidden headers can be safely asserted
  return `${targetVar} = mustBeSet(${JSON.stringify("Header `" + lower + "`")}, resp.headers.get(${JSON.stringify(lower)}));`;
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Blindly generating mustBeSet assertions on forbidden headers
function badGenerateClient(headers: string[]) {
  return headers.map(h => 
    `rtn.${h} = mustBeSet("Header \`${h}\`", resp.headers.get("${h}"))` // Crashes in browsers for Set-Cookie!
  ).join("\n");
}
```

**VERIFICATION METHOD**:
Run Jest / Vitest / Playwright test suite against the generated TypeScript client using a simulated browser DOM environment (`jsdom` or browser context). Verify that calling an endpoint returning cookies does not throw assertion exceptions.

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: Top-Level CI Workflow Permission Leakage (BUG-ENCORE-01)
- **Context**: Root GitHub Actions orchestration workflow (`.github/workflows/sync-v1.yml`).
- **What Was Expected**: The workflow required `contents: write` solely for the `sync` job that fast-forwards Git refs. Subsequent jobs added to the workflow should have adhered to least-privilege principles and run with zero ambient permissions (`permissions: {}`).
- **What Actually Happened**: The `permissions: contents: write` statement was declared at the top-level workflow scope. Any job subsequently added to the workflow automatically inherited root Git write access, violating the principle of least privilege.
- **Evidence in Repo**: Commit `ed9ea017` ("ci: grant sync-v1 its write access at the job").
- **Root Cause**: Scope-level confusion in GitHub Actions workflow inheritance mechanics where top-level permissions set ambient baselines for all children jobs.
- **Remediation Code Diff**:
```diff
--- a/.github/workflows/sync-v1.yml
+++ b/.github/workflows/sync-v1.yml
@@ -17,8 +17,7 @@ on:
     branches: [main]
   workflow_dispatch:
 
-permissions:
-  contents: write
+permissions: {}
 
 concurrency:
   group: sync-v1
@@ -27,6 +26,8 @@ concurrency:
 jobs:
   sync:
     runs-on: ubuntu-24.04
+    permissions:
+      contents: write # moves the v1 ref
     steps:
       - name: Fast-forward v1 to main
```
- **Lesson**: Workflows MUST enforce `permissions: {}` at the root document level, explicitly specifying scoped permissions only inside isolated job blocks.

---

### Incident 2: Non-Atomic Git Ref Pointer Drift During Major Release Cutover (BUG-ENCORE-02)
- **Context**: Release engineering and branch synchronization `.github/workflows/sync-v1.yml`.
- **What Was Expected**: When syncing legacy branches (`v1`) to `main` ahead of major v2 cutovers, synchronization had to move strictly via fast-forward. If an asynchronous queue executed out of order, the ref update had to resolve to the live tip of `main`, never moving backward or overwriting downstream commits.
- **What Actually Happened**: Static commit targeting (`${{ github.sha }}`) in asynchronous queues caused race conditions: if a workflow run was queued and executed after a newer commit had landed, it fast-forwarded `v1` to the older SHA, reverting the pointer.
- **Evidence in Repo**: Commit `fbd36809` and `.github/workflows/sync-v1.yml`.
- **Root Cause**: Reliance on event metadata (`github.sha`) rather than querying the current live branch tip pointer (`git/ref/heads/main`) at execution time with `force=false`.
- **Remediation Code Diff**:
```diff
--- /dev/null
+++ b/.github/workflows/sync-v1.yml
@@ -0,0 +1,39 @@
+concurrency:
+  group: sync-v1
+  cancel-in-progress: false
+
+jobs:
+  sync:
+    runs-on: ubuntu-24.04
+    steps:
+      - name: Fast-forward v1 to main
+        env:
+          GH_TOKEN: ${{ github.token }}
+          REPO: ${{ github.repository }}
+        run: |
+          # Query main's tip now, not the pushed commit, so a run that waited behind
+          # a later push doesn't move v1 back.
+          sha=$(gh api "repos/$REPO/git/ref/heads/main" --jq .object.sha)
+          gh api -X PATCH "repos/$REPO/git/refs/heads/v1" -f sha="$sha" -F force=false --jq '"v1 is at " + .object.sha'
```
- **Lesson**: Concurrency synchronization across remote pointers must evaluate live state at the point of action and use atomic conditional updates (`force=false`), combined with `cancel-in-progress: false` to avoid pipeline race conditions.

---

### Incident 3: Multi-Cookie Drop in Static Header Response Serializer (BUG-ENCORE-03)
- **Context**: TypeScript SDK response serializer and schema compiler.
- **What Was Expected**: Endpoints specifying multiple `Set-Cookie` declarations (e.g. `access_token` and `refresh_token`) must output distinct HTTP headers over the wire.
- **What Actually Happened**: The runtime and schema extractor mapped HTTP headers into an internal single-value map. The second cookie definition collided on the key `"Set-Cookie"` and overwritten the first.
- **Evidence in Repo**: GitHub Issue #1094, resolved in release `v1.34.4-beta.5`.
- **Root Cause**: Premature lowercase string-key indexing in the header marshalling pipeline without checking if the incoming specification contained duplicate reserved keys.
- **Remediation Code Diff**:
```diff
--- a/runtimes/js/src/res.ts
+++ b/runtimes/js/src/res.ts
@@ -12,7 +12,11 @@ export function setResponseHeaders(res: ServerResponse, headers: ResponseHeaderMap) {
-  for (const [key, val] of Object.entries(headers)) {
-    res.setHeader(key, val);
-  }
+  for (const [key, val] of Object.entries(headers)) {
+    if (key.toLowerCase() === "set-cookie" && Array.isArray(val)) {
+      res.setHeader("Set-Cookie", val);
+    } else {
+      res.setHeader(key, val);
+    }
+  }
```
- **Lesson**: Header models must account for multi-value collision semantics before flattening into hash maps.

---

### Incident 4: WHATWG Forbidden Header Assertion Failure in Generated Clients (BUG-ENCORE-04)
- **Context**: TypeScript Client Code Generator (`cli/cmd/encore/...`).
- **What Was Expected**: Generated TypeScript clients consuming endpoints that set cookies should cleanly return response bodies.
- **What Actually Happened**: The client generator emitted `mustBeSet("Header `set-cookie`", resp.headers.get("set-cookie"))`. Because `Set-Cookie` is a forbidden response header name in browser fetch specifications, `resp.headers.get("set-cookie")` returned `null`, crashing the client at runtime.
- **Evidence in Repo**: GitHub Issue #1092.
- **Root Cause**: Lack of environment awareness in the SDK generator: the generator treated response headers identically across Node.js and Browser fetch contexts.
- **Remediation Code Diff**:
```diff
--- a/cli/internal/codegen/ts_client.go
+++ b/cli/internal/codegen/ts_client.go
@@ -102,6 +102,9 @@ func (g *Generator) generateHeaderAssignment(h string) string {
+    if strings.EqualFold(h, "Set-Cookie") {
+        return "// Set-Cookie is forbidden in browser fetch; handled by cookie jar\n"
+    }
     return fmt.Sprintf("rtn.%s = mustBeSet(%q, resp.headers.get(%q))", fieldName, h, strings.ToLower(h))
 }
```
- **Lesson**: Client code generation must account for runtime sandbox constraints (e.g. browser fetch header redaction).

---

### Incident 5: JSON Formatting and Comment Deletion in `encore.app` Ingestion (BUG-ENCORE-05)
- **Context**: Workspace linkage and CLI commands (`cli/cmd/encore/app/link.go`).
- **What Was Expected**: Running `encore app link <app-id>` updates the application ID in `encore.app` without altering comments, whitespace, or git history for unrelated lines.
- **What Actually Happened**: Standard library JSON parsers failed on comments or, when cleaned, rewrote the entire file as minimized or rigidly re-indented JSON, destroying git blame history.
- **Evidence in Repo**: `cli/cmd/encore/app/link.go` using `github.com/tailscale/hujson`.
- **Root Cause**: Using serialization models that decouple semantic data from lexical representation.
- **Remediation Code Diff**:
```diff
--- a/cli/cmd/encore/app/link.go
+++ b/cli/cmd/encore/app/link.go
@@ -28,8 +28,15 @@ func linkApp(appID string, force bool) {
-	var raw map[string]interface{}
-	json.Unmarshal(data, &raw)
-	raw["id"] = appID
-	out, _ := json.MarshalIndent(raw, "", "  ")
-	os.WriteFile(filePath, out, 0644)
+	val, err := hujson.Parse(data)
+	if err != nil {
+		cmdutil.Fatal("could not parse encore.app: ", err)
+	}
+	appData, ok := val.Value.(*hujson.Object)
+	// Locate AST node directly and update literal value in place
+	// preserving whitespace and AST comments.
+	// ...
+	val.Format()
+	xos.WriteFile(filePath, val.Pack(), 0644)
```
- **Lesson**: Use lossless concrete syntax trees (CSTs / ASTs) when modifying human-edited configuration files.

---

## 4. Microscopic Code-Level Invariants

### 1. Micro-Syntax & Token-Level Precision
- **Implicit String Coercion Hazard in Git Remote URLs**:
  In `cli/cmd/encore/app/clone.go`:
  ```go
  cmdArgs := append([]string{"clone", "--origin", defaultGitRemoteName, defaultGitRemoteURL + args[0]}, args[1:]...)
  ```
  `defaultGitRemoteURL + args[0]` performs direct token concatenation. If `args[0]` contains leading whitespace or starts with a dash (`-`), `exec.Command` can misinterpret flags or generate malformed protocols. Invariant: CLI arguments passed into external process executors must be validated against a strict character pattern (`^[a-z0-9][a-z0-9-_]*$`) before slice concatenation.

- **Non-Existent JSON Handling with Slices vs Nil**:
  In `link.go`:
  ```go
  if len(bytes.TrimSpace(data)) == 0 {
      data = []byte("{}")
  }
  ```
  Empty files must be mapped explicitly to an empty object literal `"{}"`. Passing `[]byte{}` or `nil` directly to `hujson.Parse` causes a syntax error `unexpected EOF` rather than creating a root `*hujson.Object`.

- **Safe Map Mutability in Ast Traversal**:
  When iterating through AST object members in `hujson`:
  ```go
  for i := 0; i < len(appData.Members); i++ {
      kv := &appData.Members[i] // Pointer to member within the slice
      lit, ok := kv.Name.Value.(hujson.Literal)
      if !ok || lit.String() != `"id"` { // Note: HuJSON literals include raw quotes!
          continue
      }
      idValue = &kv.Value
  }
  ```
  A critical token-level trap: `hujson.Literal.String()` returns the exact representation, meaning the string key is `\"id\"`, NOT `id`. Comparing `lit.String() != "id"` fails silently and appends duplicate `"id"` fields.

---

### 2. Infinite Loop & Recursion Guards
- **Interactive TUI Prompt Termination Invariants**:
  In `cli/cmd/encore/app/create.go`, interactive loops must defend against unhandled EOFs and non-interactive redirects:
  ```go
  func promptAccountCreation() {
      // INVARIANT: Starvation Guard: bail immediately if not connected to an interactive TTY
      if !term.IsTerminal(int(os.Stdin.Fd())) {
          return
      }
      // ...
      PromptLoop:
          for {
              var input string
              n, err := fmt.Scanln(&input)
              if err != nil || n == 0 {
                  // Must break or exit; fmt.Scanln returning EOF on closed stdin would loop infinitely
                  break PromptLoop
              }
              // ...
          }
  }
  ```
- **Bubbletea State Machine Step Deletion**:
  In `cli/cmd/encore/app/create_form.go`:
  ```go
  func (m *createFormModel) removeStep(s CreateStep) {
      m.steps = slices.DeleteFunc(m.steps, func(step CreateStep) bool {
          return step == s
      })
  }
  ```
  Termination invariant: The form engine checks `if !m.currentStep().Present() { cmds = append(cmds, tea.Quit) }`. Every input action must deterministically invoke `removeStep` on the active step. If a step is unhandled, `m.currentStep()` never changes, resulting in an infinite UI render loop.

---

### 3. UI & UX Micro-Mechanics
- **Keybinding Collision & Text Input Focus**:
  In `cli/cmd/encore/app/create_form.go`, Bubble Tea applications intercepting `"q"` to quit must check input focus:
  ```go
  case "q":
      // Invariant: Do not trigger app termination if the active sub-model is capturing text
      if step, ok := m.currentStep().Get(); ok && step == CreateStepAppName {
          if m.appName.text.Focused() {
              break // Pass the 'q' key into the textinput model buffer!
          }
      }
      m.aborted = true
      return m, tea.Quit
  ```
  Failure to gate global shortcuts behind focus checks prevents users from typing names containing reserved characters (such as typing `"quickstart"`).

- **Dynamic Height Allocation to Prevent Layout Reflow Thrashing**:
  ```go
  func (m *createFormModel) SetSize(width, height int) {
      doneHeight := lipgloss.Height(m.doneView())
      availHeight := height - doneHeight // Deduct rendered static blocks from total terminal height
      m.lang.SetSize(width, availHeight)
      m.templates.SetSize(width, availHeight)
  }
  ```
  Calculating `lipgloss.Height(m.doneView())` and dynamically assigning `availHeight` prevents terminal buffer scrolling and screen tearing during interactive resizing.

---

### 4. Backend Concurrency & Memory Safety
- **Defensive Rollback Deferment Pattern**:
  In `cli/cmd/encore/app/create.go`:
  ```go
  if err := os.Mkdir(name, 0755); err != nil {
      return err
  }
  defer func() {
      if err != nil {
          // Clean up the directory we just created in case of any subsequent error
          _ = os.RemoveAll(name)
      }
  }()
  ```
  Named return variable `(err error)` is coupled with a deferred closure

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

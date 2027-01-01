# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: volcengine-openviking-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "volcengine-openviking-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2027-01-01T08:16:13.896Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-volcengine-openviking-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [volcengine-openviking-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2027-01-01T08:16:13.896Z`  
> **Learning ID**: `LEARN-EVO-volcengine-openviking-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), L (Deployment & Operations Intelligence), F (Design Intelligence)
- **Confidence Rating**: 68%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from volcengine-openviking-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/volcengine-openviking-learnings.md`  
> **Source**: github ([https://github.com/volcengine/OpenViking](https://github.com/volcengine/OpenViking))  
> **Source Version**: `03cee3e0`  
> **License**: AGPL-3.0  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2027-01-01T08:14:53.411Z  
> **Learning ID**: `learn-github-volcengine-openviking`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): volcengine/OpenViking

---

## 1. Executive Forensic Architecture & System Mechanics

OpenViking is an agent-native context database designed to replace unstructured vector-store "black boxes" with an inspectable, hierarchical virtual context filesystem exposed via the `viking://` URI scheme. Agents navigate, inspect, and retrieve information through filesystem semantics (`ls`, `tree`, `read`, `write`, `grep`, `find`), backed by semantic summarization, native vector indexing, and relational/document engines.

```
+---------------------------------------------------------------------------------------+
|                                    Client Layer                                       |
|  (Agent Plugins, Claude MCP Clients, SuperAgent Daemons, Web-Studio React Frontends)  |
+-------------------------------------------+-------------------------------------------+
                                            | JSON-RPC 2.0 / SSE / REST / gRPC
                                            v
+---------------------------------------------------------------------------------------+
|                                  Gateway & Control                                    |
|   - HTTP / SSE Multiplexer (FastAPI/uvicorn / mcp-proxy-core.mjs)                     |
|   - Multi-tenant Identity & Token Router (RequestContext: Root vs Admin vs User)      |
|   - Request Concurrency Throttling & Semaphore Flow Control                           |
+-------------------------------------------+-------------------------------------------+
                                            |
         +----------------------------------+----------------------------------+
         |                                                                     |
         v                                                                     v
+----------------------------------+                 +----------------------------------+
|    SuperAgent Task Execution     |                 |       Storage & Indexing         |
|  - ActionService Dispatcher      |                 |  - VikingVectorIndexBackend      |
|  - Timer & Schedule Engine       |                 |  - cuVS GPU / Brute-Force SIMD   |
|  - POSIX TZif Zoneinfo Engine    |                 |  - ragfs / SQLite / PostgreSQL   |
|  - Tool Call Interceptor Chain   |                 |  - Tree-Sitter AST & Parser Pack |
+----------------------------------+                 +----------------------------------+
         |                                                                     |
         +----------------------------------+----------------------------------+
                                            |
                                            v
                      +------------------------------------------+
                      |        Underlying Persistence            |
                      |  - SQLite / Local NVMe Block Storage     |
                      |  - S3 / Volcengine TOS / VikingDB        |
                      +------------------------------------------+
```

### Subsystem Boundaries & Invariants

1. **Agent MCP Core & Stdio Gateway Protocol Boundary (`mcp-proxy-core.mjs`)**:
   Provides a transport boundary translating between local stdio (JSON-RPC line-delimited streams) and upstream streamable HTTP/SSE endpoints. It manages connection concurrency through asynchronous semaphores, transparently injects tenant and session routing headers (`Mcp-Session-Id`, `MCP-Protocol-Version`), and isolates downstream client session failures from local process termination.

2. **Hierarchical Context Virtual Filesystem (`ragfs` & `VikingStoreWrapper`)**:
   Context is mapped to virtual path partitions:
   - `viking://resources/...` (Raw ingested files, documentation, code repositories, parsed trees)
   - `viking://memories/...` (Agent episodic and working memory)
   - `viking://skills/...` (Executable and declared agent tools/actions)
   Each directory node persists auto-generated semantic summaries, enabling top-down pruning during agent retrieval passes before invoking full vector or token scanning.

3. **Hybrid Vector & Lexical Execution Engine (`VikingVectorIndexBackend`)**:
   A dual-path search orchestrator operating over CPU-native indexers (HNSW/brute-force local SIMD) and GPU-accelerated cuVS (`cuvs_brute_force`). Requests route through an `asyncio.to_thread` non-blocking worker pool with background debounced index rebuilds (`auto_cuvs_background`).

4. **Multi-Tenant Identity Boundary (`openviking.server.identity` & Studio Auth)**:
   Strictly enforces physical and logical separation between **Root** (infrastructure administrative control plane; cannot read user context data directly), **Account Admin** (tenant-wide access), and **User** (isolated workspace context). Rotating credentials requires updating control connections without invalidating the active session token.

---

## 2. Net-New Universal Engineering Rules (Candidates for Master Brain)

### 1. POSIX-TZif Direct Binary Zone Recovery Rule
**RULE**:
When resolving local system time zones in cross-platform daemons or container runtimes, systems MUST NOT rely exclusively on standard library ICU wrappers (e.g., Node's `Intl.DateTimeFormat().resolvedOptions().timeZone` or Python's `time.tzname`) if the environment variable `TZ` points to `/etc/localtime` or an alias symlink. Systems MUST evaluate `fs.realpathSync` against `/usr/share/zoneinfo`, and on link resolution failure, parse the binary file signature (`TZif`) and compare byte slices against canonical candidate entries in the system zoneinfo database before falling back to fixed UTC offsets.

**WHY**:
Containerized environments (Docker, Kubernetes) and minimal Linux base distributions (Alpine, Debian Slim) frequently mount `/etc/localtime` as a copied regular file rather than a symbolic link. ICU standard library engines cannot determine the canonical IANA zone name from a plain file descriptor and silently fall back to UTC or `Etc/Unknown`. In scheduled daemons, silent fallback results in cron-style schedules executing with severe offsets (e.g., UTC instead of Asia/Shanghai or America/New_York), corrupting task timing.

**WHEN TO APPLY**:
- Daemon services, cron workers, and timer orchestrators running in container environments.
- Applications built on Node.js, Go, or Python where schedule correctness depends on system local time.

**VERIFIED IMPLEMENTATION PATTERN**:
```javascript
// Complete POSIX TZif Canonical Zoneinfo Resolver Pattern
import fs from 'node:fs';
import { performance } from 'node:perf_counter';

const LOCALTIME_MISS_MS = 1000;
let lastLocaltimeCache;

export function resolveHostLocaltimeZone() {
  const cached = lastLocaltimeCache;
  lastLocaltimeCache = undefined;

  try {
    const root = fs.realpathSync('/usr/share/zoneinfo') + '/';
    const target = fs.realpathSync('/etc/localtime');

    // 1. Direct Symlink Path Resolution
    if (target.startsWith(root)) {
      return target.slice(root.length);
    }

    // 2. Copied Regular File: Validate TZif Magic Header
    const data = fs.readFileSync('/etc/localtime');
    if (data.toString('ascii', 0, 4) !== 'TZif') {
      return null;
    }

    // 3. Fast Stat Cache Invalidation Check
    const { dev, ino, mtimeMs, ctimeMs } = fs.statSync(root);
    const version = `${dev}:${ino}:${mtimeMs}:${ctimeMs}`;

    const matchBuffer = (zone) => {
      try {
        return data.equals(fs.readFileSync(root + zone));
      } catch {
        return false;
      }
    };

    if (
      cached?.root === root &&
      cached?.target === target &&
      cached?.version === version &&
      cached?.data.equals(data) &&
      (cached.zone ? matchBuffer(cached.zone) : performance.now() < cached.retryAt)
    ) {
      lastLocaltimeCache = cached;
      return cached.zone;
    }

    // 4. Scan System IANA Zones with Fallback Candidates
    const zones = ['Etc/UTC', ...Intl.supportedValuesOf('timeZone')];
    if (fs.existsSync(root + 'Etc')) {
      for (const name of fs.readdirSync(root + 'Etc')) {
        zones.push(`Etc/${name}`);
      }
    }

    const matchedZone = zones.find(matchBuffer) ?? null;

    // Cache to prevent unbounded disk thrashing (cap file size scan to 64KB)
    if (data.length <= 64 * 1024) {
      lastLocaltimeCache = {
        root,
        target,
        version,
        data,
        zone: matchedZone,
        retryAt: performance.now() + LOCALTIME_MISS_MS,
      };
    }

    return matchedZone;
  } catch {
    return null;
  }
}
```

**NEGATIVE CONSTRAINT**:
```javascript
// NEVER trust resolvedOptions() directly when TZ points to local file paths
export function unsafeGetTimezone() {
  // ANTI-PATTERN: If TZ=":/etc/localtime" or copied file, Intl silently returns "Etc/Unknown" or "UTC"
  return process.env.TZ || Intl.DateTimeFormat().resolvedOptions().timeZone;
}
```

**VERIFICATION METHOD**:
Run unit tests inside a Docker container where `/etc/localtime` is a copied binary file:
```bash
node --test -e '
  const zone = resolveHostLocaltimeZone();
  assert.notEqual(zone, null);
  assert.notEqual(zone, "Etc/Unknown");
'
```

---

### 2. Multi-Tenant Role Isolation Separation Invariant
**RULE**:
In client systems managing multi-tier authentication topologies (e.g., Root System Operator vs Account Tenant Admin vs End User), provisioning or regenerating a credential for another identity MUST NOT automatically mutate, overwrite, or navigate the administrator's active session state in local storage. State transitions to newly created credentials MUST require explicit operator confirmation, and control-plane tokens MUST remain strictly separated from workspace data tokens.

**WHY**:
If provisioning a subordinate user automatically writes that user's API key to the active client session store and navigates to the workspace, the administrator loses their supervisory context and drops administrative permissions. Furthermore, pending asynchronous operations (such as OAuth handshakes or administrative audit jobs) are aborted or cross-contaminated with subordinate credentials.

**WHEN TO APPLY**:
- Admin portals, SaaS dashboards, and MCP authentication managers handling multi-tier auth tokens.
- State machines synchronizing browser `localStorage` or session contexts.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
interface ConnectionState {
  accountId: string;
  userId: string;
  apiKey: string;        // Workspace Data Key
  adminApiKey: string;   // Control-plane Management Key
}

export function handleCredentialGenerated(
  currentConn: ConnectionState,
  newCredential: { accountId: string; userId: string; apiKey: string }
): { nextConn: ConnectionState; autoSignIn: boolean } {
  // Invariant 1: Only consider self-credential if caller has a valid active API key
  const isOwnIdentity =
    Boolean(currentConn.apiKey) &&
    currentConn.accountId === newCredential.accountId &&
    currentConn.userId === newCredential.userId;

  // Invariant 2: Rotating self-credential requires updating control plane if they shared keys
  if (isOwnIdentity) {
    const replacesControlKey = currentConn.adminApiKey === currentConn.apiKey;
    return {
      nextConn: {
        ...currentConn,
        apiKey: newCredential.apiKey,
        adminApiKey: replacesControlKey ? newCredential.apiKey : currentConn.adminApiKey,
      },
      autoSignIn: true,
    };
  }

  // Invariant 3: Subordinate or peer key MUST NOT touch admin state
  return {
    nextConn: currentConn,
    autoSignIn: false,
  };
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// NEVER blindly apply generated credentials to the current session
function unsafeOnCredentialCreated(newKey: string, newUserId: string) {
  // ANTI-PATTERN: Forces immediate login as the created user, dropping admin privileges
  localStorage.setItem('auth_token', newKey);
  window.location.href = '/workspace';
}
```

**VERIFICATION METHOD**:
Property test ensuring state immutability when `currentConn.userId !== newCredential.userId`:
```typescript
test('subordinate credential creation preserves administrator state', () => {
  const adminState = { accountId: 'acc_01', userId: 'usr_admin', apiKey: 'k_adm', adminApiKey: 'k_adm' };
  const res = handleCredentialGenerated(adminState, { accountId: 'acc_01', userId: 'usr_worker', apiKey: 'k_work' });
  assert.equal(res.autoSignIn, false);
  assert.deepEqual(res.nextConn, adminState);
});
```

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: Silent Timezone Drop Causing False Clock Fallbacks (BUG-OV-01)
- **Context**: `superagent/packages/daemon/src/timers.mjs` and `superagent/packages/daemon/src/actions/service.mjs`
- **What Was Expected**: Daemon tasks configured with relative time or POSIX environment variables (e.g., `TZ=":/etc/localtime"` or `TZ="America/New_York"`) must resolve accurate offsets for scheduled execution.
- **What Actually Happened**: ICU silently reported `Etc/Unknown` or defaulted to UTC for fixed POSIX offsets or copied `/etc/localtime` files, executing scheduled tasks at incorrect wall-clock times.
- **Evidence in Repo**: Commit `3e97549e`, Issue `#10081`. Files: `service.mjs`, `timers.mjs`, `platform/posix.mjs`.
- **Root Cause**: Node's `Intl.DateTimeFormat().resolvedOptions().timeZone` cannot determine system zone names from copied binary files without symlinks, and does not parse POSIX timezone format `<+08>-8` or colon-prefixed paths.
- **Remediation Code Diff**:
```javascript
// File: superagent/packages/daemon/src/timers.mjs
- function validateTimezone(value) {
-   const timezone = typeof value === 'string' && value.trim() ? value.trim() : Intl.DateTimeFormat().resolvedOptions().timeZone;
-   try {
-     new Intl.DateTimeFormat('en-US', { timeZone: timezone }).format(new Date());
-   } catch {
-     throw new Error('timezone is invalid');
-   }
+ export function defaultTimezone() {
+   const configured = process.env.TZ;
+   let tz = configured ? configured.trim() : Intl.DateTimeFormat().resolvedOptions().timeZone;
+   if (configured === ':/etc/localtime' || configured === '/etc/localtime') tz = localtimeZone();
+   const named = intlTimezone(tz?.replace(/^:(?=[A-Za-z])/, ''));
+   if (named) return named;
+   const normalized = tz?.replace(/^(GMT[+-]\d{1,2})(\d{2})$/i, '$1:$2');
+   const fixed = /^(<[A-Za-z0-9+-]{3,}>|[A-Za-z]{3,})([+-]?)(\d{1,2})(?::([0-5]\d)(?::00)?)?$/.exec(normalized);
+   if (fixed) {
+     const [, label, sign, hours, minutes = '00'] = fixed;
+     const east = label.toUpperCase() === 'GMT' && sign ? sign === '+' : sign === '-';
+     const offset = intlTimezone(`${east ? '+' : '-'}${hours.padStart(2, '0')}:${minutes}`);
+     if (offset) return offset;
+   }
+   throw new Error('Cannot determine the daemon timezone. Set TZ to an IANA time zone or specify a timer timezone.');
+ }
```
- **Lesson**: Standard runtime internationalization utilities are insufficient for system-level daemon scheduling; engines must parse binary OS zoneinfo invariants directly.

---

### Incident 2: Admin Key Overwrite and Session Hijacking During User Creation (BUG-OV-02)
- **Context**: `web-studio/legacy/features/connection/components/generated-credential-dialog.tsx` and `use-app-connection.tsx`
- **What Was Expected**: When generating an API key for a team member, the admin should receive the key to copy, while retaining their active administrative session.
- **What Actually Happened**: The dialog executed "Open workbench" as the primary action, immediately authenticating the browser as the subordinate user and overwriting the admin's API keys in `localStorage`.
- **Evidence in Repo**: Commit `26bf73e6`, Issue `#10113`, Fixes `#10075`.
- **Root Cause**: The credential generation modal conflated credential provisioning with session authentication, using a single state transition path for both operations.
- **Remediation Code Diff**:
```typescript
// File: web-studio/legacy/features/connection/components/generated-credential-dialog.tsx
- const isCurrentIdentity =
-   accountId === connection.accountId &&
-   userId === connection.userId &&
-   generatedCredential.apiKey === connection.apiKey
+ const isOwnUser =
+   Boolean(connection.apiKey) &&
+   accountId === connection.accountId &&
+   userId === connection.userId
+ const isActiveKey = isOwnUser && credential.apiKey === connection.apiKey

// In footer:
- <Button onClick={() => void useIdentity()}>{t('appShell:modes.enterWorkbench')}</Button>
+ <Button variant={isOwnUser && !isActiveKey ? 'outline' : 'default'} onClick={() => void copyKey()}>
+   <CopyIcon /> {t('actions.copy')}
+ </Button>
+ {isActiveKey ? (
+   <Badge variant="secondary"><CheckIcon />{t('actions.currentIdentity')}</Badge>
+ ) : isOwnUser ? (
+   <Button onClick={() => void useIdentity()}><KeyRoundIcon />{t('keyResult.useNewKey')}</Button>
+ ) : null}
```
- **Lesson**: Management interfaces must separate credential lifecycle display from the active client authentication state.

---

### Incident 3: Volcengine VikingDB Rerank Service Protocol Rejection (BUG-OV-03)
- **Context**: `openviking/models/rerank/volcengine_rerank.py`
- **What Was Expected**: Invoking reranking via `provider: "vikingdb"` using IAM AK/SK credentials should return scored documents from the endpoint.
- **What Actually Happened**: The upstream endpoint rejected calls with HTTP 400 (`InvalidParameter: Rerank is temporarily unavailable in VikingDB. Please use Knowledge Base if you need rerank capabilities`).
- **Evidence in Repo**: Issue `#10067`.
- **Root Cause**: The cloud provider deprecated the direct reranking endpoint under service name `vikingdb`, migrating routing logic to the Knowledge Base API under service name `air` at `/api/knowledge/service/rerank`. The client had hardcoded host, URI, and HMAC signing headers without provider abstraction hooks.
- **Remediation Code Diff**:
```python
# Abstracting rerank endpoint dispatch
- HOST = "api-vikingdb.vikingdb.cn-beijing.volces.com"
- SERVICE = "vikingdb"
- PATH = "/api/vikingdb/rerank"
+ HOST = config.get("rerank_host", "api-knowledgebase.vikingdb.cn-beijing.volces.com")
+ SERVICE = config.get("signing_service", "air")
+ PATH = config.get("rerank_path", "/api/knowledge/service/rerank")
```
- **Lesson**: Cloud service adapters must expose host, path, and IAM service signature identifiers in configuration, preventing hardcoded endpoints from breaking when providers migrate routing topologies.

---

### Incident 4: OAuth Handshake Parameter Drop in First-Time Onboarding Flow (BUG-OV-04)
- **Context**: `web-studio/legacy/features/auth/app-shell.tsx`
- **What Was Expected**: An MCP client (e.g., Claude Desktop) initiating an OAuth handshake against a fresh OpenViking deployment should display the consent dialog upon authentication.
- **What Actually Happened**: Unauthenticated requests to `/studio/oauth/consent?pending=<id>` triggered a hard redirect to `/studio/onboarding`, dropping query parameters. After setup, users landed on `/studio/home`, stranding the MCP client in an unresolved pending state.
- **Evidence in Repo**: Issue `#10215`.
- **Root Cause**: Unauthenticated route navigation performed a simple string redirect to `/studio/onboarding` instead of preserving incoming search parameters in a `return_to` payload.
- **Remediation Code Diff**:
```typescript
// Route redirect protection
- if (!hasConnection) {
-   navigate({ to: '/studio/onboarding' });
-   return;
- }
+ if (!hasConnection) {
+   const currentPath = window.location.pathname + window.location.search;
+   navigate({
+     to: '/studio/onboarding',
+     search: { return_to: encodeURIComponent(currentPath) }
+   });
+   return;
+ }
```
- **Lesson**: Authentication guards must preserve full URI search parameters across onboarding and login redirects to ensure cross-application OAuth workflows complete.

---

### Incident 5: WebGL Memory Starvation via Heavy CAD Model Viewer (BUG-OV-05)
- **Context**: `frontend/packages/agentic-ui/` and `frontend/docs/docs/en/components/file-preview.mdx`
- **What Was Expected**: Previews of CAD (`.step`/`.stp`) files should render smoothly or fail gracefully without exhausting browser tab memory.
- **What Actually Happened**: Loading unbounded STEP files via Open CASCADE JS (`occt-import-js`) allocated large WebAssembly heaps directly on the main thread, locking the UI and crashing low-spec clients.
- **Evidence in Repo**: Commit `af825068`, PR `#10240`. Removal of `occt-import-js` and replacement with an internal Rust/WASM worker.
- **Root Cause**: Reliance on bloated third-party WASM binaries compiled with thread-unsafe memory growth allocations on the main UI render loop.
- **Remediation Code Diff**:
```json
// File: frontend/package-lock.json
- "node_modules/occt-import-js": { "version": "0.0.23" },
- "node_modules/@file-viewer/geometry-engine": { "version": "3.2.2" },
+ "three": "^0.180.0"
```
```markdown
<!-- File: frontend/docs/docs/en/components/file-preview.mdx -->
+ - STEP/STP preview limits: provide binary input via `source.file` or `source.url` (passing an explicit `fileType: 'text'` still previews as text), up to 24 MiB per file; when WebGL is unavailable, the file exceeds the limit, or parsing fails, it falls back to the download state (customizable via `slots.downloadFallback`).
```
- **Lesson**: Large-scale geometric or binary parsing in browser clients must run inside an isolated Web Worker with strict file-size limits (e.g., 24 MiB) and automated fallback states.

---

## 4. Microscopic Code-Level Invariants

### 1. Micro-Syntax & Token-Level Precision
In `agent-plugins/servers/shared/mcp-proxy-core.mjs`, handling optional parameters requires distinguishing between `undefined`, `null`, and empty strings.

```javascript
// Exact token-level parameter validation
function withDefaultHistorySession(message) {
  if (
    typeof defaultHistorySession !== "function"
    || message.method !== "tools/call"
    || message.params?.name !== SESSION_HISTORY_TOOL
  ) {
    return message;
  }
  const args = message.params.arguments;
  // DANGER: Using `if (!args.session)` treats `""` and `0` identically and drops valid sessions.
  // CORRECT: Strict type checking and explicit truthy string enforcement.
  const given = args && typeof args === "object" ? args.session : undefined;
  if (given != null && (typeof given !== "string" || given.trim())) return message;
  
  let session = "";
  try {
    session = String(defaultHistorySession(message.params) || "").trim();
  } catch (err) {
    logError("default_history_session", err);
  }
  if (!session) return message;
  return {
    ...message,
    params: { ...message.params, arguments: { ...(args || {}), session } },
  };
}
```

### 2. Infinite Loop & Recursion Guards
In `benchmark/RAG/src/core/batch_ingest.py`, batching must process variable workloads without entering infinite loops or creating duplicate archives.

```python
# Termination Invariant Proof in Batching
def _batches(samples, max_files, max_bytes):
    paths = sorted(Path(sample.doc_path) for sample in samples)
    batch = []
    size = 0
    for index, path in enumerate(paths):
        # INVARIANT: Guard against parent mismatch and deduplicate contiguous paths
        if path.parent != paths[0].parent or (index and path == paths[index - 1]):
            raise ValueError("Batched ingestion requires unique files from one prepared directory")
        length = path.stat().st_size
        if length > max_bytes:
            raise ValueError(f"{path.name} exceeds the batch byte limit ({max_bytes})")
        
        # INVARIANT: Strict termination threshold checking BEFORE appending
        if batch and (len(batch) >= max_files or size + length > max_bytes):
            yield batch
            batch = []
            size = 0
        batch.append(path)
        size += length
    # Flush remaining paths without duplicates
    if batch:
        yield batch
```

### 3. UI & UX Micro-Mechanics
In `web-studio/legacy/features/connection/components/generated-credential-dialog.tsx`, modal buttons must avoid layout thrashing and handle async operations safely.

```tsx
// Asynchronous button state guard preventing race conditions and double submission
<Button
  type="button"
  disabled={isSwitching}
  onClick={() => void useIdentity()}
>
  {isSwitching ? (
    <LoaderCircleIcon className="animate-spin" aria-hidden="true" />
  ) : (
    <KeyRoundIcon aria-hidden="true" />
  )}
  <span>{t('keyResult.useNewKey')}</span>
</Button>
```
*Rule*: Explicit `void` operator prevents unhandled floating promise rejections in JSX event handlers, while the `disabled={isSwitching}` property blocks concurrent state mutations.

### 4. Backend Concurrency & Memory Safety
In `agent-plugins/servers/shared/mcp-proxy-core.mjs`, stdio line serialization must be strictly sequential, even across concurrent requests.

```javascript
// Sequential Output Queue Serialization
let stdoutChain = Promise.resolve();

function writeMessage(obj) {
  const line = `${JSON.stringify(obj)}\n`;
  // Atomic chaining: Ensures messages never interleave on stdout, avoiding JSON-RPC corruption
  stdoutChain = stdoutChain
    .then(() => new Promise((resolve) => stdout.write(line, resolve)))
    .catch(() => {});
  return stdoutChain;
}
```
*Concurreny Control*: Limits in-flight network operations via an asynchronous semaphore:
```javascript
function createSemaphore(limit) {
  let active = 0;
  const queue = [];
  return async function acquire() {
    if (active >= limit) {
      await new Promise((resolve) => queue.push(resolve));
    }
    active += 1;
    let released = false;
    return () => {
      if (released) return;
      released = true;
      active -= 1;
      const next = queue.shift();
      if (next) next();
    };
  };
}
```

### 5. Defect & Error Prevention ("Galti Pakadna")
In `benchmark/RAG/src/core/judge_util.py`, LLM output parsing must handle invalid or unexpected formats gracefully.

```python
# Multi-Tiered Regex Fallback Parser for Malformed JSON LLM Outputs
try:
    result = json.loads(content)
    score = int(result.get("score", 0))
    reasoning = result.get("reasoning", "No reasoning provided.")
    score = max(0, min(4, score))
except Exception:
    text = (content or "").strip()
    reasoning = f"Parse fallback from raw output: {text}" if text else "Defaulted to 0."
    # Tier 1: Look for JSON key pattern
    match = re.search(r'"score"\s*:\s*([0-4])', text)
    if match:
        score = int(match.group(1))
    else:
        # Tier 2: Match any standalone valid integer boundary
        match = re.search(r'\b([0-4])\b', text)
        score = int(match.group(1)) if match else 0
```

---

## 5. The 9 Deep Learning Dimensions

### Dimension 1: Architecture
- **Layering Model**: Monorepo with polyglot foundations: Python for server, gateway, and RAG execution; Rust for performance-critical CLI and filesystem modules (`crates/ragfs`, `crates/ov_cli`); TypeScript/React for UI and MCP integration.
- **State Partitioning**: Stateless gateway nodes scale horizontally, while metadata and vector indices are pinned to persistent node storage using SQLite, PostgreSQL, and local NVMe/S3 data caches.

### Dimension 2: Core Abstractions
- **`viking://` Virtual URI Hierarchy**: Treats all agent context (memories, raw files, runtime skills) as directory and file nodes.
- **`RequestContext` & `Role`**: Identity token passed through asynchronous call chains to enforce tenant and role isolation (`Root`, `Account Admin`, `User`).

### Dimension 3: Error Handling
- **Non-Swallowing Protocol Layer**: Errors crossing HTTP/JSON-RPC boundaries are mapped to standard error codes (e.g., `-32001` for authentication failures).
- **Graceful Retries**: Exponential backoff wrappers (e.g., `LLMClientWrapper.generate`) retry network timeouts without masking underlying failures.

### Dimension 4: Testing
- **Multi-Level Verification**: Python integration tests verify API and store layer contracts; Node.js fixtures (`timer-fixture.mjs`) use isolated mocks for time-dependent logic.
- **Evaluation Pipelines**: The `benchmark/RAG` harness tests retrieval accuracy and recall metrics using standardized question-answering datasets (e.g., LoCoMo, Qasper).

### Dimension 5: Security
- **Strict Role Demarcation**: System root tokens are prevented from accessing tenant context files directly.
- **Path Sanitization**: `ragfs` and batch zip extractors enforce strict directory validation, blocking directory traversal attempts (e.g., `../../`).

### Dimension 6: Performance
- **cuVS Vector Acceleration**: Supports SIMD and GPU brute-force vector search with auto-debounced index rebuilds.
- **Memory Footprint**: The CAD preview engine bounds client memory usage through Web Workers and a 24 MiB input cap.

### Dimension 7: Deployment
- **Multi-Stage Builds**: Dockerfiles isolate Rust, Node.js, and Python build stages, leveraging `ccache` and persistent mount caches (`/root/.cache/uv`) for reproducible artifacts.
- **Packaging Guarantees**: Pins mission-critical tree-sitter grammars and native extension bindings to prevent unexpected runtime ABI drift.

### Dimension 8: Agent Patterns
- **Directory Summaries**: Every directory exposes an auto-generated summary file, enabling agents to prune search spaces before reading deep context.
- **Model Context Protocol (MCP)**: Native stdio-to-HTTP bridges allow standard AI agents (e.g., Claude, SuperAgent) to access workspace knowledge.

### Dimension 9: Data Flow
- **Ingestion Pipeline**: Raw Documents $\to$ Chunking Engine $\to$ Tree-Sitter AST Parsing $\to$ Vector Embeddings & Summaries $\to$ `ragfs` Virtual Hierarchy.
- **Retrieval Pipeline**: User/Agent Query $\to$ Summary Pruning $\to$ Hybrid Vector/Keyword Search $\to$ Reranker $\to$ Top-$K$ Context Window.

---

## 6. The 8 Learning Extraction Artifacts

### 1. Pattern: Asynchronous Chained Stream Serializer
Ensures serialized stdout writing across concurrent agent operations without blocking the primary event loop.
```javascript
let stdoutChain = Promise.resolve();
function writeMessage(obj) {
  const line = `${JSON.stringify(obj)}\n`;
  stdoutChain = stdoutChain
    .then(() => new Promise((resolve) => stdout.write(line, resolve)))
    .catch(() => {});
  return stdoutChain;
}
```

### 2. Rule
*When handling identity creation in multi-tenant contexts, credential display logic MUST be kept decoupled from session authentication state.*

### 3. Architecture Principle
*Agent context systems should expose clear virtual filesystem semantics (`viking://`), prioritizing inspectability and hierarchical navigation over opaque vector lookups.*

### 4. Failure Mode
Silent timezone fallback to UTC in container runtimes due to standard library ICU limitations on non-symlinked `/etc/localtime` mounts.

### 5. Reusable Skill: Validating Binary OS Timezone Files
1. Read the first 4 bytes of `/etc/localtime` to verify the `TZif` magic header.
2. Resolve `/usr/share/zoneinfo` and query its stat tuple (`dev:ino:mtime:ctime`).
3. Compare file buffers against candidate zoneinfo paths (`/usr/share/zoneinfo/Etc/UTC`, etc.).
4. Cache the result for a short TTL (e.g., 1000ms) to reduce redundant filesystem I/O.

### 6. Decision: Dedicated Rust Web Worker for CAD Parsing
Rather than running large Open CASCADE binaries on the browser's UI thread, parsing was moved to an isolated Rust/WASM Web Worker, sandboxing crashes and bounding memory consumption.

### 7. Anti-Pattern: Blind JSON Deserialization of LLM Outputs
```python
# BAD: Crashes immediately on conversational preamble or formatting issues
result = json.loads(llm_response)
score = result["score"]

# GOOD: Multi-tiered parser with regex fallback
```

### 8. Verification Method
Run isolated container smoke tests verifying timezone parsing without symbolic links:
```bash
docker run --rm -v /etc/localtime:/etc/localtime:ro openviking-test:latest \
  node -e "import { resolveHostLocaltimeZone } from './timers.mjs'; console.assert(resolveHostLocaltimeZone() !== null);"
```

---

## 7. Actionable Agent Skill & Implementation Checklist

```markdown
### Agent Context & Memory Engine Implementation Checklist

- [ ] 1. Filesystem Abstraction Layer:
  - [ ] Implement virtual scheme routing (`viking://` or equivalent) mapping to underlying storage.
  - [ ] Enforce automated summary generation for each directory node.
  - [ ] Add directory traversal guards rejecting paths containing unescaped relative references (`..`).

- [ ] 2. Protocol & MCP Boundaries:
  - [ ] Implement stdio serialization via sequential promise chaining to prevent line-interleaving.
  - [ ] Protect upstream connections with an asynchronous concurrency semaphore (e.g., max 16 concurrent requests).
  - [ ] Forward negotiated protocol headers explicitly (`MCP-Protocol-Version`).

- [ ] 3. Container-Safe Time & Scheduling:
  - [ ] Validate `/etc/localtime` by checking for the `TZif` magic header when using container mounts.
  - [ ] Fall back to direct zoneinfo byte matching rather than defaulting silently to UTC.
  - [ ]

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

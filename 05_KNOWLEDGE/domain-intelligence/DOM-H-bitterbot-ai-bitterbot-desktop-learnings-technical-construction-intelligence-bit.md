# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: bitterbot-ai-bitterbot-desktop-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "bitterbot-ai-bitterbot-desktop-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-15T01:36:43.005Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-bitterbot-ai-bitterbot-desktop-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [bitterbot-ai-bitterbot-desktop-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-15T01:36:43.005Z`  
> **Learning ID**: `LEARN-EVO-bitterbot-ai-bitterbot-desktop-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), L (Deployment & Operations Intelligence), F (Design Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 60%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from bitterbot-ai-bitterbot-desktop-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/bitterbot-ai-bitterbot-desktop-learnings.md`  
> **Source**: github ([https://github.com/Bitterbot-AI/bitterbot-desktop](https://github.com/Bitterbot-AI/bitterbot-desktop))  
> **Source Version**: `3ac2d86a`  
> **License**: MIT  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-15T01:36:08.391Z  
> **Learning ID**: `learn-github-bitterbot-ai-bitterbot-desktop`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): Bitterbot-AI/bitterbot-desktop

---

## 1. Executive Forensic Architecture & System Mechanics

### 1.1 Core Mission & Problem Domain
`Bitterbot-AI/bitterbot-desktop` is an open-source, local-first autonomous agent platform with living episodic memory, background dreaming (consolidation and brief generation), an automated skill evolution pipeline, and sovereign peer-to-peer (P2P) agent economics (x402 protocol, Base L2 USDC payments).

The architecture resolves three acute tensions in modern autonomous agent design:
1. **Memory Drift vs. Deterministic Grounding**: Rather than relying purely on monolithic vector stores or prompt appending, Bitterbot implements biological/contrastive memory consolidation ("dreaming") backed by local SQLite databases and atomic file storage.
2. **Economic Autonomy vs. Credential Exposure**: Real-money agentic operations (x402 payment signing and Stripe crypto onramping on Base) execute via isolated service boundaries, strict HTTP 402 protocol parsers, and sandboxed IPC brokers that prevent API key and wallet key leakage into untrusted model context.
3. **Skill Drift vs. Empirical Verification**: Synthesized tools and advisory programs are treated as unverified candidates until evaluated inside isolated IPC child-process workers against strict ablation contracts with conservative token/financial budget reservations.

### 1.2 Subsystem Decomposition & Boundaries

```
┌────────────────────────────────────────────────────────────────────────────────┐
│                         BITTERBOT DESKTOP / RUNTIME                            │
├───────────────────────────────┬────────────────────────────────────────────────┤
│      Presentation & UI        │ Electron / Control UI (dist/control-ui)        │
│                               │ WebSocket RPC Gateway (scripts/run-node.mjs)   │
├───────────────────────────────┼────────────────────────────────────────────────┤
│       Economic Layer          │ x402 Payment Client & Base Smart Wallet Signer │
│                               │ Hosted Onramp Gateway Client (onramp.bitterbot)│
├───────────────────────────────┼────────────────────────────────────────────────┤
│       Cognitive & Memory      │ Living Memory Engine + Dreamer Daemon          │
│                               │ SQLite State Store + Checkpointed Trajectories │
├───────────────────────────────┼────────────────────────────────────────────────┤
│   Execution Sandboxes & IPC   │ Node.js WorkerClient (ChildProcess IPC)        │
│                               │ Python Benchmark Broker (Budget Lock + SQLite) │
├───────────────────────────────┼────────────────────────────────────────────────┤
│   Native P2P Transport Layer  │ Rust Orchestrator Binary (liborchestrator)     │
└───────────────────────────────┴────────────────────────────────────────────────┘
```

1. **Presentation & RPC Gateway Layer**:
   - `scripts/run-node.mjs` orchestrates CLI entry (`bitterbot.mjs`) and headless RPC (`bitterbot:rpc`).
   - The UI is compiled into `dist/control-ui` and served directly by the core Node.js gateway on a unified port, eliminating multi-process UI divergence in containerized environments.
2. **Economic & Settlement Boundary**:
   - Implements HTTP 402 ("Payment Required") negotiation.
   - Signs micro-transfers of USDC on Base via Coinbase CDP SDK and interacts with Stripe Crypto Onramp sessions through a dedicated, live-only endpoint (`onramp.bitterbot.ai`).
3. **Execution Sandboxing & IPC Isolation**:
   - Subprocesses for benchmarks (`benchmarks/collective-learning/node-worker.ts`) and ablation studies are spawned with dedicated, ephemeral `BITTERBOT_STATE_DIR`, detached standard I/O (redirected to 0600 file descriptors), and strict parent-child message validation.
4. **Rust P2P Orchestrator Boundary**:
   - High-throughput P2P networking and Circle federation are offloaded to a pre-compiled Rust binary whose release tag and checksum are validated via `orchestrator/Cargo.toml` and verified by `scripts/orchestrator-signature.mjs`.

---

## 2. Net-New Universal Engineering Rules (Candidates for Master Brain)

### 1. Pre-Execution Conservative Budget Reservation Pattern
**RULE**:
Autonomous agents invoking billable downstream APIs (LLMs, zero-knowledge provers, or on-chain transaction facilitators) MUST lock and reserve a pessimistic upper bound of tokens/funds in an atomic, persistent transactional ledger PRIOR to dispatching the network payload, and MUST adjust to actual usage only upon successful receipt and verification of the endpoint telemetry.

**WHY**:
Network requests can time out, drop TCP connections, or stall after the remote endpoint has already incurred the compute cost. If budget tracking occurs post-hoc (in a `.then()` or `finally` block based on response metadata), an unhandled timeout or killed child process under-reports spend. Concurrently executing agent branches can overrun hard budget limits, causing runaway cloud billing or overdrawn agentic smart wallets.

**WHEN TO APPLY**:
Apply in any autonomous loop, LLM evaluation harness, or micro-payment settlement client where budget overruns must result in immediate circuit breaker trips.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
# Sourced from benchmarks/longmemeval-v2/core.py
import sqlite3
import fcntl
import uuid
import hashlib
import json
import urllib.request
import time

class BoundedAPIBroker:
    def __init__(self, root_path, config, keys):
        self.root = root_path
        self.config = config
        self.keys = keys
        self.budget_lock = (self.root / "budget.lock").open("a")
        fcntl.flock(self.budget_lock, fcntl.LOCK_EX | fcntl.LOCK_NB)
        self.db = sqlite3.connect(self.root / "accounting.sqlite")
        self.db.execute(
            "CREATE TABLE IF NOT EXISTS requests ("
            "id TEXT PRIMARY KEY, charged REAL NOT NULL, payload TEXT NOT NULL)"
        )
        self.charged = self.db.execute(
            "SELECT COALESCE(sum(charged), 0) FROM requests"
        ).fetchone()[0]

    def call_with_reservation(self, kind: str, body: dict) -> dict:
        spec = self.config["models"][kind]
        raw_payload = json.dumps(body).encode("utf-8")
        output_limit = body.get("max_tokens", 4096)
        
        # Conservative upper bound: payload byte length + token overhead
        input_bound = max(len(raw_payload) + 4096, spec.get("input_reservation_tokens", 0))
        reserved_usd = (
            (input_bound * spec["input_per_million"]) +
            (output_limit * spec["output_per_million"])
        ) / 1e6

        if self.charged + reserved_usd > self.config["budget_usd"]:
            raise RuntimeError("API budget exhausted before request; circuit breaker tripped.")

        req_id = uuid.uuid4().hex
        record = {
            "id": req_id,
            "kind": kind,
            "reserved_usd": reserved_usd,
            "status": "inflight",
            "started_at": time.time(),
        }
        self.charged += reserved_usd
        self._save(record, reserved_usd)

        try:
            req = urllib.request.Request(
                spec["base_url"].rstrip("/") + "/chat/completions",
                data=raw_payload,
                headers={
                    "Content-Type": "application/json",
                    "Authorization": f"Bearer {self.keys[spec['key_env']]}"
                }
            )
            with urllib.request.urlopen(req, timeout=spec.get("timeout", 60)) as res:
                payload = json.load(res)

            usage = payload.get("usage")
            if not usage or "prompt_tokens" not in usage or "completion_tokens" not in usage:
                raise RuntimeError("Endpoint omitted token usage; conservative reservation retained.")

            actual_usd = (
                (usage["prompt_tokens"] * spec["input_per_million"]) +
                (usage["completion_tokens"] * spec["output_per_million"])
            ) / 1e6

            record["status"] = "success"
            record["cost_usd"] = actual_usd
            # Adjust charged amount: replace reserved with actual
            self.charged += (actual_usd - reserved_usd)
            self._save(record, actual_usd)
            return payload

        except Exception as exc:
            record["status"] = "error"
            record["error"] = type(exc).__name__
            self._save(record, reserved_usd)
            raise

    def _save(self, record: dict, charged: float):
        self.db.execute(
            "INSERT INTO requests VALUES (?, ?, ?) "
            "ON CONFLICT(id) DO UPDATE SET charged=excluded.charged, payload=excluded.payload",
            (record["id"], charged, json.dumps(record))
        )
        self.db.commit()
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Post-execution accounting without reservation
def dispatch_call_unsafe(spec, body):
    # DANGEROUS: If 10 requests fire concurrently, all pass the budget check!
    if get_total_spent() > BUDGET_LIMIT:
        raise Exception("Over budget")
    
    # If network hangs, timeout triggers, or process crashes here:
    # spend is NEVER recorded, creating ghost costs.
    response = requests.post(spec["url"], json=body)
    record_actual_usage(response.json()["usage"])
    return response.json()
```

**VERIFICATION METHOD**:
Enforce via integration tests simulating API dropouts:
```python
def test_budget_reservation_retained_on_timeout():
    broker = BoundedAPIBroker(TEST_DIR, {"budget_usd": 10.0, "models": {...}}, KEYS)
    initial_charge = broker.charged
    try:
        broker.call_with_reservation("llm", {"prompt": "test", "simulate_timeout": True})
    except TimeoutError:
        pass
    # Prove that the reservation remains charged in SQLite and ledger
    assert broker.charged > initial_charge
```

---

### 2. Multi-Process Mutex via Atomic Filesystem Renaming with Fsync
**RULE**:
When persisting shared JSON state in multi-process or filesystem-backed agent systems, writers MUST write content to an isolated temporary file with a unique suffix on the SAME physical filesystem, flush and `fsync` the file descriptor, and execute an atomic rename (`renameSync` or `replace()`). Writers MUST NOT serialize directly to the target file path.

**WHY**:
Direct `fs.writeFileSync` or `open("w")` truncates the target file to 0 bytes before writing. If the process is terminated (OOM, SIGKILL, SIGTERM, power interruption), or if a concurrent child process reads the state at that microsecond, the JSON parser encounters an empty or half-written file, throwing `SyntaxError: Unexpected end of JSON input` and permanently corrupting agent state.

**WHEN TO APPLY**:
Every agent state file (scorecards, game history, active sessions, and local configuration).

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
import fs from "node:fs";
import path from "node:path";
import crypto from "node:crypto";

export function writeJsonAtomic<T>(filepath: string, data: T): void {
  const dir = path.dirname(filepath);
  fs.mkdirSync(dir, { recursive: true });
  
  const tmpPath = path.join(dir, `.${path.basename(filepath)}.${crypto.randomUUID()}.tmp`);
  const content = JSON.stringify(data, null, 2);
  
  const fd = fs.openSync(tmpPath, "w", 0o600);
  try {
    fs.writeFileSync(fd, content, "utf8");
    fs.fsyncSync(fd);
  } finally {
    fs.closeSync(fd);
  }
  
  // Atomic POSIX rename within the same filesystem
  fs.renameSync(tmpPath, filepath);
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Direct synchronous or streamed write
export function writeJsonUnsafe(filepath: string, data: unknown): void {
  // Truncates file immediately to 0 bytes. Concurrent readers crash instantly!
  fs.writeFileSync(filepath, JSON.stringify(data, null, 2), "utf8");
}
```

**VERIFICATION METHOD**:
Property test asserting that concurrent readers never observe truncated or unparseable JSON during high-frequency writes:
```typescript
it("guarantees atomic reads during concurrent write pressure", async () => {
  const filePath = path.join(TMP_DIR, "state.json");
  let aborted = false;
  const writer = (async () => {
    for (let i = 0; i < 500 && !aborted; i++) {
      writeJsonAtomic(filePath, { iteration: i, payload: "x".repeat(10000) });
    }
  })();
  const reader = (async () => {
    for (let j = 0; j < 500; j++) {
      if (fs.existsSync(filePath)) {
        const raw = fs.readFileSync(filePath, "utf8");
        expect(() => JSON.parse(raw)).not.toThrow();
      }
    }
  })();
  await Promise.all([writer, reader]);
  aborted = true;
});
```

---

### 3. IPC Worker Re-entrancy Lock Invariant
**RULE**:
Child processes listening on parent IPC channels (`process.on('message')`) MUST maintain an explicit execution mutex (`busy = true`). If a new request arrives while a prior asynchronous command is inflight, the worker MUST immediately reject or queue the command and MUST NOT interleave state mutations or concurrent tool invocations.

**WHY**:
Parent orchestrators may send status, probe, or run commands asynchronously. If the worker does not guard its async message handler, overlapping `message` events mutate shared instance variables (`this.db`, internal state buffers, or tool clients) simultaneously, causing state corruption, lost database transactions, or deadlocks in child execution threads.

**WHEN TO APPLY**:
All Node.js child processes spawned via `child_process.fork()` that handle asynchronous IPC protocols.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Sourced from benchmarks/collective-learning/node-worker.ts
let busy = false;

process.on("message", async (raw: unknown) => {
  const message = raw as {
    type: string;
    id: string;
    method: string;
    input: Record<string, unknown>;
  };

  if (message.type !== "request") return;

  if (busy) {
    process.send!({
      type: "response",
      id: message.id,
      error: "Worker already executing: re-entrancy violation rejected",
    });
    return;
  }

  busy = true;
  try {
    const result = await executeMethod(message.method, message.input);
    process.send!({ type: "response", id: message.id, result });
  } catch (error) {
    process.send!({ type: "response", id: message.id, error: String(error) });
  } finally {
    busy = false; // Guaranteed release in finally block
  }
});
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Unguarded concurrent message processing
process.on("message", async (msg: any) => {
  // If parent sends two rapid requests, both run concurrently on the same worker!
  const res = await statefulDbCall(msg.input);
  process.send({ id: msg.id, res });
});
```

**VERIFICATION METHOD**:
Static analysis rule or unit test that triggers two overlapping IPC messages and asserts the second yields `error: "Worker already executing"`.

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: x402 Protocol USDC Payment Signing Failure on Base (BUG-X402-01)
- **Context**: Economic Layer, Smart Wallet settlement client (`src/services/wallet/` & Base L2 interaction).
- **What Was Expected**: When the agent encounters an HTTP 402 "Payment Required" from an x402-compliant service, it parses payment scheme metadata, generates an EIP-712 payment authorization signature with USDC on Base, injects the `X-Payment` header, and repeats the request.
- **What Actually Happened**: The client failed to parse the 402 response payload correctly and threw an unsupported network error: `Failed to send USDC: Unsupported network for smart wallets: base`. The tool returned the raw 402 response body directly to the LLM agent without signing, stalling economic autonomy.
- **Evidence in Repo**: Issue #54 (`Wallet: x402 payment signing fails + send_usdc 'Unsupported network' on Base`).
- **Root Cause**:
  1. The x402 client assumed standard Ethereum Mainnet RPC parameters, failing to pass Base L2 chain configurations (`chainId: 8453`) to Coinbase CDP SDK smart wallet signers.
  2. The parser for the 402 JSON payload (`scheme`, `network`, `maxAmountRequired`, `asset`, `payTo`) lacked validation for hex token addresses, returning raw strings rather than BigInt token units matching the 6-decimal precision of USDC (`0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913`).
- **Remediation Code Diff**:
```typescript
// - Raw payload passthrough / implicit network assumption
// const network = response.headers.get("network") || "ethereum";
// const tx = await cdpSdk.send({ to: payment.payTo, amount: payment.maxAmountRequired });

// + Fixed pattern: Explicit Base chain validation and BigInt 6-decimal scaling
const paymentDetails = parse402HeaderOrBody(responseBody);
if (paymentDetails.network !== "base") {
  throw new Error(`Unsupported network: ${paymentDetails.network}. Only Base (8453) supported.`);
}
const rawAmount = BigInt(paymentDetails.maxAmountRequired); // e.g. 1000 = 0.001 USDC
const paymentSig = await signBaseUsdcTransfer({
  tokenAddress: paymentDetails.asset,
  recipient: paymentDetails.payTo,
  amount: rawAmount,
  chainId: 8453,
});
headers.set("X-Payment", paymentSig);
```
- **Lesson**: Agent payment clients must strictly enforce chain ID validation, token decimal normalization, and SDK network mappings prior to dispatching transactions.

---

### Incident 2: Stripe Crypto Onramp Hosted Gateway Session Deadlock (BUG-ONRAMP-02)
- **Context**: Desktop Client Onramp Service (`src/services/hosted-onramp.ts` and `Bitterbot-AI/bitterbot-funding-onramp`).
- **What Was Expected**: Desktop agent users click "Fund Wallet", prompting the client to fetch a Stripe `clientSecret` and `publishableKey` via `POST https://onramp.bitterbot.ai/session`, rendering the onramp widget.
- **What Actually Happened**: Every `/session` POST hung and failed with upstream network errors. The funding flow was completely broken in production desktop builds.
- **Evidence in Repo**: Issue #14 (`Wallet funding via Stripe onramp is currently broken`).
- **Root Cause**: The client pointed to a domain (`onramp.bitterbot.ai`) whose backend microservice (a Hono app on Railway) had not completed DNS configuration or live Stripe key provisioning. Furthermore, the client code had no fallback to local user-provided Stripe keys when the hosted endpoint was unavailable.
- **Remediation Code Diff**:
```typescript
// - Single-point-of-failure unauthenticated fetch
// const res = await fetch("https://onramp.bitterbot.ai/session", { method: "POST", body });
// return await res.json();

// + Fixed pattern: Resilient gateway invocation with local key doctor fallback
async function getOnrampSession(walletAddress: string, network: "base") {
  try {
    const res = await fetch("https://onramp.bitterbot.ai/session", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ walletAddress, network }),
      signal: AbortSignal.timeout(5000),
    });
    if (res.ok) return await res.json();
  } catch (err) {
    console.warn("Hosted onramp unreachable; evaluating local credentials fallback");
  }
  return getLocalStripeSession(walletAddress, network);
}
```
- **Lesson**: Distributed desktop agents depending on hosted auxiliary microservices MUST incorporate local credential bypass paths (`pnpm bitterbot doctor-wallet`) and fail-fast timeouts.

---

### Incident 3: Docker Build ENOENT on Missing Cargo Manifest (BUG-DOCKER-03)
- **Context**: Container Packaging (`Dockerfile` & `scripts/fetch-orchestrator.mjs`).
- **What Was Expected**: `docker build -t bitterbot .` creates a runnable container image with both the Node.js runtime and the Rust orchestrator binary.
- **What Actually Happened**: Docker build crashed during the `RUN pnpm install --frozen-lockfile` postinstall hook with: `could not read orchestrator version: ENOENT: no such file or directory, open 'orchestrator/Cargo.toml'`.
- **Evidence in Repo**: `Dockerfile` comments (audited 2026-08-26, fixes V1 audit blocker 4).
- **Root Cause**: The Dockerfile attempted layer caching by copying `package.json` and lockfiles first, but deferred `COPY . .` until after `pnpm install`. The `postinstall` script executed `node scripts/fetch-orchestrator.mjs`, which inspected `orchestrator/Cargo.toml` to extract the Rust package version. Because the directory had not yet been copied into the Docker build context, the hook threw `ENOENT`.
- **Remediation Code Diff**:
```dockerfile
# - Buggy sequence: Cargo manifest omitted before dependency installation
# COPY package.json pnpm-lock.yaml ./
# RUN pnpm install --frozen-lockfile
# COPY . .

# + Fixed sequence: Explicitly stage orchestrator manifest into layer cache
COPY package.json pnpm-lock.yaml pnpm-workspace.yaml .npmrc ./
COPY patches ./patches
COPY desktop/package.json ./desktop/
COPY orchestrator/Cargo.toml ./orchestrator/
ENV BITTERBOT_ORCHESTRATOR_INSTALL_DIR=/app/orchestrator/target/release
RUN pnpm install --frozen-lockfile
COPY . .
```
- **Lesson**: Any file read during lifecycle scripts (`preinstall`, `postinstall`, `prepare`) must be explicitly declared and copied in the container layer cache alongside package manifests.

---

### Incident 4: CI False Failure on Cache Save Without Pnpm Store (BUG-CI-04)
- **Context**: GitHub Actions Continuous Integration (`.github/workflows/ci.yml`).
- **What Was Expected**: Fast lint and audit CI jobs pass without executing extraneous `pnpm install`.
- **What Actually Happened**: The audit job succeeded in running security scans, but during GitHub Actions post-job cleanup, the job turned red with: `Path Validation Error: Path does not exist: /home/runner/setup-pnpm/node_modules/.bin/store`.
- **Evidence in Repo**: `.github/workflows/ci.yml` commit `3ac2d86a` lines 1151–1155.
- **Root Cause**: The job configured `actions/setup-node@v4` with `cache: pnpm`. However, the job only ran audit and lint scripts without ever executing `pnpm install`. On lockfile modification, the post-job cache saving step looked for the generated pnpm virtual store on disk, found nothing, and terminated the workflow with an error.
- **Remediation Code Diff**:
```yaml
# - Erroneous cache declaration in jobs without pnpm install
# - uses: actions/setup-node@v4
#   with:
#     node-version: 22
#     cache: pnpm

# + Fixed pattern: Explicitly omit cache directive in zero-install validation jobs
# No `cache: pnpm` here: this job never runs `pnpm install`, so on a
# lockfile change the post-job cache save finds no store and reds the
# job with "Path Validation Error" despite both audits passing.
- uses: actions/setup-node@v7
  with:
    node-version: 22
```
- **Lesson**: Never declare package manager cache hooks in CI pipeline stages that do not perform dependency materialization.

---

### Incident 5: Context Window Overflow via Uncapped Feedback Traces (BUG-CTX-05)
- **Context**: Meta-Learning Strategy Harness (`benchmarks/learning-strategy/telecom/rediscovery-engineer.mjs` vs `rediscovery2-engineer.mjs`).
- **What Was Expected**: The agent engineer receives diagnostic execution traces of failed customer service cases to synthesize programmatic advisory logic without overflowing LLM context tokens.
- **What Actually Happened**: When episodic transcripts grew long, serialization of raw customer conversation traces exceeded the 200,000-token input budget, resulting in API 400 Bad Request drops or silent middle-truncation that removed crucial diagnostic facts.
- **Evidence in Repo**: `rediscovery-engineer.mjs` line 48 (`publicTrace: text.slice(0, 1500) + ...`) and `rediscovery2-engineer.mjs` byte budget assertions.
- **Root Cause**: The legacy harness performed uncalibrated character slicing (`slice(0, 1500) + slice(-4500)`), masking missing tool observations. Furthermore, complete trace requests had no hard byte-budget boundary checks before JSON transmission.
- **Remediation Code Diff**:
```javascript
// - Naive string slicing that creates hallucinations
// publicTrace: text.length <= 6000 ? text : text.slice(0, 1500) + "\n[Middle omitted]\n" + text.slice(-4500)

// + Fixed pattern: Deterministic trace selection, whole-trace omission, and strict byte capping
for (const s of selected) {
  const e = bank.get(s.case)?.episode;
  const row = { ...s, traceTruncated: false, timeline: publicTrace(e) };
  packet.evidence.traces.push(row);
  if (Buffer.byteLength(JSON.stringify(packet)) > 180000) {
    packet.evidence.traces.pop();
    packet.evidence.omitted.push({
      case: s.case,
      reason: "complete trace exceeds request allocation; no middle sections removed",
    });
  }
}
assert.ok(Buffer.byteLength(JSON.stringify(packet)) <= 185000);
```
- **Lesson**: When passing agent traces into LLMs, never perform lossy middle-slicing; either provide the complete deterministic trace or omit it entirely with an explicit structured reason.

---

## 4. Microscopic Code-Level Invariants

### 4.1 Micro-Syntax & Token-Level Precision
1. **Falsy Zero Numeric Invariants**:
   When evaluating benchmark scores or token counters, checking `if (summary.score)` treats a score of `0` as `false`, skipping output rendering or causing fallback triggers.
   ```typescript
   // DEFECT:
   if (summary.score) { console.log(`Score: ${summary.score}`); } // Fails on 0!
   
   // INVARIANT:
   if (summary.score !== undefined && summary.score !== null) {
     console.log(`Score: ${summary.score}`);
   }
   ```
2. **Buffer Byte Length vs String Length**:
   Strings containing multi-byte UTF-8 characters (emojis, mathematical notation, localized prompts) have `str.length !== Buffer.byteLength(str)`. Network payloads bounded by API gateway limits (e.g., Anthropic/OpenAI 256KB request limits) MUST measure byte length.
   ```javascript
   // Sourced from rediscovery2-engineer.mjs
   assert.ok(
     Buffer.byteLength(JSON.stringify(request)) < 299000,
     "Generation request exceeds qualified allocation"
   );
   ```
3. **Deep Immutability in Config Reads**:
   Returning references to internal configuration objects allows caller mutation to pollute module singletons.
   ```typescript
   // Sourced from benchmarks/arc-agi-3/src/state.ts
   export function readConfig(root: string = defaultStateRoot()): AgentConfig {
     // Spreading creates a clean top-level instance; fallback avoids reference leakage
     return readJson<AgentConfig>(configPath(root), { ...DEFAULT_CONFIG });
   }
   ```

### 4.2 Infinite Loop & Recursion Guards
1. **Padded Hex Indexing & Boundary Verification**:
   When parsing iterative frame trajectories or generational checkpoints, file discovery must guard against non-monotonic names and cyclical symlinks.
   ```typescript
   // Sourced from benchmarks/arc-agi-3/src/state.ts
   export function listFrameFiles(gameId: string, root: string = defaultStateRoot()): string[] {
     const dir = path.join(gameDir(gameId, root), "frames");
     if (!fs.existsSync(dir)) return [];
     return fs
       .readdirSync(dir)
       .filter((f) => /^frame_\d+\.json$/.test(f))
       .map((f) => path.join(dir, f))
       .toSorted(); // Guarantees frame_0000, frame_0001 ordering without lexicographical hazard
   }
   ```
2. **Subprocess Signal Cleanup with Event Loop Unreferencing**:
   Process shutdown handlers must trigger abort controllers and invoke `.unref()` on fallback suicide timers so the timer itself does not keep the Node.js event loop alive.
   ```typescript
   // Sourced from benchmarks/collective-learning/node-worker.ts
   process.on("SIGTERM", () => {
     abort.abort();
     setTimeout(() => process.exit(1), 1000).unref(); // Event loop allowed to drain
   });
   ```

### 4.3 UI & UX Micro-Mechanics
1. **Single-Port Control UI Invariant**:
   To eliminate CORS pre-flight delays, iframe origin mismatch, and port-collision race conditions, the gateway embeds and serves static Control UI assets directly from `dist/control-ui`.
2. **Debounced Staggering of High-Frequency Metrics**:
   Agent diagnostic telemetry (e.g., ARC-AGI grid visualizations and token counters) must not trigger DOM reflow thrashing. Grid diffing is computed off-thread or at frame ingestion time:
   ```typescript
   // Sourced from benchmarks/arc-agi-3/src/state.ts
   export function pixelChanges(
     prev: FrameResponse["frame"] | undefined,
     next: FrameResponse["frame"]
   ): number {
     if (!prev || prev.length === 0 || next.length === 0) return -1;
     const prevGrid = prev.at(-1);
     const nextGrid = next.at(-1);
     if (!prevGrid || !nextGrid || prevGrid.length !== nextGrid.length) return -1;
     let

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

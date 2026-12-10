# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: microsoft/agent-governance-toolkit Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "microsoft/agent-governance-toolkit",
  "source_url": "https://github.com/microsoft/agent-governance-toolkit",
  "source_version": "c80f7654",
  "license": "MIT",
  "timestamp": "2026-12-10T07:12:48.786Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-microsoft-agent-governance-toolkit",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [microsoft/agent-governance-toolkit](https://github.com/microsoft/agent-governance-toolkit) (Revision: `c80f7654`).  
> **License**: MIT | **Timestamp**: `2026-12-10T07:12:48.786Z`  
> **Learning ID**: `learn-github-microsoft-agent-governance-toolkit`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), L (Deployment & Operations Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 52%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from microsoft/agent-governance-toolkit:

# Forensic Learning Record (Deep Inspection): microsoft/agent-governance-toolkit

> **Canonical Artifact**: `07_PROJECT_LEARNING/microsoft-agent-governance-toolkit-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/microsoft/agent-governance-toolkit](https://github.com/microsoft/agent-governance-toolkit))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-10T07:12:46.868Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `microsoft/agent-governance-toolkit`
- **Description**: AI Agent Governance Toolkit — Policy enforcement, zero-trust identity, execution sandboxing, and reliability engineering for autonomous AI agents. Covers 10/10 OWASP Agentic Top 10.
- **Primary Language / Ecosystem**: Python
- **Discovered Manifests / Configurations**: README.md, Dockerfile
- **Stars / Engagement**: 6662 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: README.md, Dockerfile.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `agent-governance-antigravity-cli/assets/extensions/agt-global-policy/hooks/after-tool.mjs`
```
// Copyright (c) Microsoft Corporation.
// Licensed under the MIT License.

import { inspectToolResult } from "../lib/policy.mjs";
import {
  emitSystemBlock,
  extractAntigravityToolResponse,
  loadHookInput,
  loadHookPolicyState,
  runHookMain,
  writeHookOutput,
} from "../lib/hook-runtime.mjs";

await runHookMain(async () => {
  const input = await loadHookInput();
  const state = await loadHookPolicyState(import.meta.url);
  const result = await inspectToolResult(
    state,
    {
      toolName: input.tool_name,
      toolResult: extractAntigravityToolResponse(input.tool_response),
    },
    { sessionId: input.session_id },
  );

  if (result?.suppressOutput) {
    await writeHookOutput({
      decision: "deny",
      reason: result.additionalContext ?? "AGT suppressed suspicious tool output.",
      suppressOutput: true,
    });
  } else if (result?.additionalContext) {
    await writeHookOutput({
      hookSpecificOutput: {
        additionalContext: result.additionalContext,
      },
    });
  } else {
    await writeHookOutput({});
  }
}, async (error) => {
  await emitSystemBlock(`AGT after-tool hook failed closed: ${error.message}`);
});

```

### Core Architecture Module: `agent-governance-antigravity-cli/assets/extensions/agt-global-policy/hooks/before-agent.mjs`
```
// Copyright (c) Microsoft Corporation.
// Licensed under the MIT License.

import { evaluatePromptSubmission } from "../lib/policy.mjs";
import {
  emitSystemBlock,
  loadHookInput,
  loadHookPolicyState,
  runHookMain,
  writeHookOutput,
} from "../lib/hook-runtime.mjs";

await runHookMain(async () => {
  const input = await loadHookInput();
  const state = await loadHookPolicyState(import.meta.url);
  const result = await evaluatePromptSubmission(
    state,
    { prompt: input.prompt },
    { sessionId: input.session_id },
  );

  if (result?.modifiedPrompt) {
    await writeHookOutput({
      decision: "deny",
      reason: result.modifiedPrompt,
      systemMessage: "AGT blocked an unsafe prompt before Antigravity CLI planning began.",
    });
  } else if (result?.additionalContext) {
    await writeHookOutput({
      hookSpecificOutput: {
        additionalContext: result.additionalContext,
      },
    });
  } else {
    await writeHookOutput({});
  }
}, async (error) => {
  await emitSystemBlock(`AGT before-agent hook failed closed: ${error.message}`);
});

```

### Core Architecture Module: `agent-governance-antigravity-cli/assets/extensions/agt-global-policy/hooks/before-tool.mjs`
```
// Copyright (c) Microsoft Corporation.
// Licensed under the MIT License.

import { evaluatePreToolUse } from "../lib/policy.mjs";
import {
  emitSystemBlock,
  loadHookInput,
  loadHookPolicyState,
  runHookMain,
  writeHookOutput,
} from "../lib/hook-runtime.mjs";

await runHookMain(async () => {
  const input = await loadHookInput();
  const state = await loadHookPolicyState(import.meta.url);
  const toolArgs = input.tool_input ?? input.toolArgs;
  const result = await evaluatePreToolUse(
    state,
    {
      cwd: input.cwd,
      toolArgs,
      toolName: input.tool_name,
    },
    { sessionId: input.session_id },
  );

  if (result?.permissionDecision === "deny") {
    await writeHookOutput({
      decision: "deny",
      reason: result.permissionDecisionReason,
    });
  } else if (result?.additionalContext) {
    await writeHookOutput({
      systemMessage: result.additionalContext,
    });
  } else {
    await writeHookOutput({});
  }
}, async (error) => {
  await emitSystemBlock(`AGT before-tool hook failed closed: ${error.message}`);
});

```

### Core Architecture Module: `agent-governance-antigravity-cli/assets/extensions/agt-global-policy/hooks/session-start.mjs`
```
// Copyright (c) Microsoft Corporation.
// Licensed under the MIT License.

import { loadHookPolicyState, runHookMain, writeHookOutput } from "../lib/hook-runtime.mjs";

await runHookMain(async () => {
  const state = await loadHookPolicyState(import.meta.url);
  await writeHookOutput({
    hookSpecificOutput: {
      additionalContext: state.policy.additionalContext.join("\n"),
    },
    systemMessage: "AGT Antigravity governance policy is active.",
  });
}, async (error) => {
  await writeHookOutput({
    systemMessage: `AGT Antigravity governance could not load startup context: ${error.message}`,
  });
});

```

### Core Architecture Module: `agent-governance-antigravity-cli/assets/extensions/agt-global-policy/lib/hook-runtime.mjs`
```
// Copyright (c) Microsoft Corporation.
// Licensed under the MIT License.

import { fileURLToPath } from "node:url";
import { loadPolicy } from "./policy.mjs";

export async function loadHookInput() {
  const chunks = [];
  for await (const chunk of process.stdin) {
    chunks.push(chunk);
  }

  const payload = Buffer.concat(chunks).toString("utf8").trim();
  return payload ? JSON.parse(payload) : {};
}

export async function loadHookPolicyState(importMetaUrl) {
  return loadPolicy({
    extensionRoot: fileURLToPath(new URL("..", importMetaUrl)),
  });
}

export function extractAntigravityToolResponse(toolResponse) {
  return {
    error: toolResponse?.error,
    llmContent: toolResponse?.llmContent,
    returnDisplay: toolResponse?.returnDisplay,
  };
}

export async function writeHookOutput(output) {
  await new Promise((resolve, reject) => {
    const onError = (error) => {
      process.stdout.off("error", onError);
      reject(error);
    };
    process.stdout.once("error", onError);
    process.stdout.write(`${JSON.stringify(output ?? {})}\n`, "utf8", () => {
      process.stdout.off("error", onError);
      resolve();
    });
  });
}

export async function writeHookStderr(message) {
  await new Promise((resolve) => {
    process.stderr.write(`${String(message ?? "").trim()}\n`, "utf8", resolve);
  });
}

export async function runHookMain(handler, onError) {
  try {
    await handler();
  } catch (error) {
    await onError(error instanceof Error ? error : new Error(String(error)));
  }
}

export async function emitSystemBlock(message) {
  await writeHookStderr(message);
  process.exitCode = 2;
}

```

### Core Architecture Module: `agent-governance-claude-code/hooks/common.mjs`
```
// Copyright (c) Microsoft Corporation.
// Licensed under the MIT License.

export async function readHookInput() {
  const chunks = [];
  for await (const chunk of process.stdin) {
    chunks.push(chunk);
  }

  if (chunks.length === 0) {
    return {};
  }

  const text = Buffer.concat(chunks).toString("utf8").trim();
  return text ? JSON.parse(text) : {};
}

export function writeHookOutput(payload) {
  process.stdout.write(`${JSON.stringify(payload)}\n`);
}

```

### Core Architecture Module: `agent-governance-claude-code/hooks/pre-tool-use.mjs`
```
// Copyright (c) Microsoft Corporation.
// Licensed under the MIT License.

import { readHookInput, writeHookOutput } from "./common.mjs";
import { evaluatePreToolUse, loadPolicy } from "../lib/policy.mjs";

try {
  const input = await readHookInput();
  const state = await loadPolicy();
  writeHookOutput(await evaluatePreToolUse(state, input));
} catch (error) {
  process.stderr.write(
    `AGT governance denied the tool call because policy evaluation failed closed: ${error instanceof Error ? error.message : String(error)}\n`,
  );
  process.exit(2);
}

```

### Core Architecture Module: `agent-governance-claude-code/hooks/session-start.mjs`
```
// Copyright (c) Microsoft Corporation.
// Licensed under the MIT License.

import { readHookInput, writeHookOutput } from "./common.mjs";
import { buildSessionStartResult, loadPolicy } from "../lib/policy.mjs";

try {
  const input = await readHookInput();
  const state = await loadPolicy();
  writeHookOutput(buildSessionStartResult(state, input));
} catch (error) {
  process.stderr.write(
    `AGT governance could not initialize the Claude session because startup evaluation failed closed: ${error instanceof Error ? error.message : String(error)}\n`,
  );
  process.exit(2);
}

```

### Core Architecture Module: `agent-governance-claude-code/hooks/user-prompt-submit.mjs`
```
// Copyright (c) Microsoft Corporation.
// Licensed under the MIT License.

import { readHookInput, writeHookOutput } from "./common.mjs";
import { evaluatePromptSubmission, loadPolicy } from "../lib/policy.mjs";

try {
  const input = await readHookInput();
  const state = await loadPolicy();
  writeHookOutput(await evaluatePromptSubmission(state, input));
} catch (error) {
  process.stderr.write(
    `AGT governance blocked the prompt because prompt evaluation failed closed: ${error instanceof Error ? error.message : String(error)}\n`,
  );
  process.exit(2);
}

```

### Core Architecture Module: `agent-governance-codex-cli/hooks/common.mjs`
```
// Copyright (c) Microsoft Corporation.
// Licensed under the MIT License.

export async function readHookInput() {
  const chunks = [];
  for await (const chunk of process.stdin) {
    chunks.push(chunk);
  }

  if (chunks.length === 0) {
    return {};
  }

  const text = Buffer.concat(chunks).toString("utf8").trim();
  return text ? JSON.parse(text) : {};
}

export function writeHookOutput(payload) {
  process.stdout.write(`${JSON.stringify(payload)}\n`);
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #4569** (2026-12-10): **[Bug]: HyperLightSandboxProvider never runs the ring gate or breach detector in execute_code**
  *Symptoms*: ### Package  agent-sandbox  ### Description  HyperLightSandboxProvider.create_session applies the ring's constraints and stores a RingEnforcer and RingBreachDetector for the session, like the Docker and ACA providers. In execute_code all three providers then read the ring back from the stored session config to run the subprocess gate and record the call with the breach detector:  ```python cfg_ring = getattr(cfg, 'ring', None) if cfg else None if ring_enforcer is not None and cfg_ring is not None:     ... ```  Docker and ACA store the SandboxConfig, which has a ring field. Hyperlight stores the HyperlightConfig built by HyperlightConfig.from_sandbox_config, and that dataclass has no ring field. So cfg_ring is always None for Hyperlight and the whole block is skipped (hyperlight_provider/provider.py, "Ring subprocess gate (#2666)").  The result is that a Hyperlight session created with SandboxConfig(ring=RING_3_SANDBOX) runs code that Docker and ACA refuse for the same config, RingBreachDetector.record_call is never called, and a tripped circuit breaker does not block anything. The create_session part of ring enforcement (network allowlist and tools stripped at ring 3) does work; only the execute_code gate is dead.  tests/test_ring_enforcement_wiring.py says "All three providers (Docker, Hyperlight, ACA) respect ring enforcement" and "execute_code raises PermissionError when the ring denies SUBPROCESS", but the only Hyperlight test covers create_session, so this was not caught

- **Issue #4562** (2026-12-10): **[Bug]: ACASandboxProvider returns a READY session when the egress policy could not be applied**
  *Symptoms*: ### Package  agent-sandbox  ### Description  ACASandboxProvider.create_session applies the session's egress policy after the Azure sandbox has been created. If SandboxClient.set_egress_policy raises, _apply_egress_policy catches the exception and only logs a warning (aca_sandbox_provider.py, "Failed to apply egress policy on sandbox ..."). The sandbox is then registered and returned as SessionStatus.READY.  According to the provider's own comments, a sandbox with no policy applied keeps Azure's default-allow egress. So a session requested with the default deny-all policy, or with a network_allowlist, can run code with unrestricted outbound network access after a transient egress API error, and the caller has no signal other than a log line.  This is currently intended behaviour: test_egress_policy_failure_is_logged_not_raised asserts it, and docs/proposals/AZURE-SANDBOX-ISOLATION-DESIGN.md says egress API failures "are logged because the sandbox may already exist". I think it should fail closed instead, in line with the README's description of the egress policy as "fail-closed" and with docs/policies/ai-security-guidance.md ("if the enforcement mechanism errors, the operation is denied, not permitted").  #### Expected Result  `create_session` should follow the project's fail-closed contract: if the egress policy cannot be applied, it raises, the half-configured sandbox is deleted, and no session is registered or returned.  #### Actual Result  The exception from `set_egress_po

### D4: Resource Lifecycle & Leak Defenses
- Memory allocation, socket lifecycle, and handle cleanup observed from bug fixes and PR deltas.

### D5: Boundary Deserialization & Encoding
- Schema deserialization, payload validation, and untrusted input guards.

### D6: Cross-Platform & Runtime Gotchas
- Platform variance, OS-specific gotchas, and environment discrepancies detected in issue reports.

### D7: Build, CI/CD, Deployment & Tooling
- Toolchain requirements, dependencies, and packaging specs verified against remote manifests.

### D8: Forensic Bug Fixes & Real Production Code Patches
Observed empirical fixes and code patches:

### Incident Patch 1: `49bf7eed` (2026-12-10)
**Commit Message**: fix(agentmesh/identity): guard AgentIdentity.Verify against bad key length (#4283)

* fix(agentmesh/identity): guard AgentIdentity.Verify against bad key length

ed25519.Verify panics when len(publicKey) != 32. FromJSON populates PublicKey
directly from untrusted JSON with no length check, and its doc promises a
rehydrated identity "can Verify peer signatures" — so attacker-supplied
identity JSON with a short/long public_key crashes the process on Verify.
TrustManager.VerifyPeer already guards this; Verify should too. Return false
for a wrong-length key.

An existing test wrapped the call in recover() noting the panic was "expected";
tightened it to assert no panic and a false result (fails pre-fix).

Signed-off-by: Pratik Dhanave <[REDACTED_EMAIL]>

* chore: add the Microsoft MIT license header to identity.go and identity_test.go

The header was missing on main too; touching the files surfaces the
License Header check, so add the standard header both files' siblings
carry.

Signed-off-by: PratikDhanave <[REDACTED_EMAIL]>

---------

Signed-off-by: Pratik Dhanave <[REDACTED_EMAIL]>
Signed-off-by: PratikDhanave <[REDACTED_EMAIL]>

**File**: `agent-governance-golang/packages/agentmesh/identity.go` (modified, +12/-0)
```diff
@@ -1,3 +1,6 @@
+// Copyright (c) Microsoft Corporation.
+// Licensed under the MIT License.
+
 package agentmesh
 
 import (
@@ -38,7 +41,16 @@ func (a *AgentIdentity) Sign(data []byte) ([]byte, error) {
 }
 
 // Verify checks a signature against data using the agent's public key.
+//
+// The public key length is validated first because ed25519.Verify panics on a
+// key that is not exactly ed25519.PublicKeySize bytes. Identities rehydrated
+// via FromJSON carry an attacker-influenced public key of arbitrary length, so
+// a malformed key must fail verification rather than crash the process. This
+// mirrors the guard already present in TrustManager.VerifyPeer.
 func (a *AgentIdentity) Verify(data, signature []byte) bool {
+	if len(a.PublicKey) != ed25519.PublicKeySize {
+		return false
+	}
 	return ed25519.Verify(a.PublicKey, data, signature)
 }
 
```

**File**: `agent-governance-golang/packages/agentmesh/identity_test.go` (modified, +12/-11)
```diff
@@ -1,3 +1,6 @@
+// Copyright (c) Microsoft Corporation.
+// Licensed under the MIT License.
+
 package agentmesh
 
 import (
@@ -247,19 +250,17 @@ func TestPublicIdentityWrongKeyLengthRejects(t *testing.T) {
 		PublicKey: ed25519.PublicKey([]byte("short-key")),
 	}
 
-	// ed25519.Verify will panic or return false with wrong key length
-	// We need to catch this
-	func() {
-		defer func() {
-			if r := recover(); r != nil {
-				// This is expected - wrong key length causes panic in ed25519
-				t.Logf("ed25519.Verify panicked with wrong key length as expected: %v", r)
-			}
-		}()
-		if badId.Verify(data, sig) {
-			t.Error("wrong key length should not verify")
+	// Verify must reject a malformed public key by returning false, not by
+	// panicking: identities rehydrated from untrusted JSON (FromJSON) can carry
+	// an arbitrary-length key, and a panic would be a remotely reachable DoS.
+	defer func() {
+		if r := recover(); r != nil {
+			t.Fatalf("Verify panicked on wrong key length (should return false): %v", r)
 		}
 	}()
+	if badId.Verify(data, sig) {
+		t.Error("wrong key length should not verify")
+	}
 }
 
 func TestPublicIdentityWrongSignatureLengthRejects(t *testing.T) {
```

---

### Incident Patch 2: `f16e2842` (2026-12-10)
**Commit Message**: fix(agent-sandbox): enforce the session ring in HyperLightSandboxProvider.execute_code (#4570)

* fix(agent-sandbox): enforce the session ring in HyperLightSandboxProvider.execute_code

execute_code reads the session's ring from the stored session config to
run the ring subprocess gate and the breach detector. Docker and ACA
store the SandboxConfig, which has a ring field. Hyperlight stores the
HyperlightConfig, which had none, so the ring always read as None and
the gate was skipped: a Ring 3 Hyperlight session ran code the other
two providers refuse, RingBreachDetector.record_call was never called,
and a tripped circuit breaker blocked nothing.

HyperlightConfig now has a ring field and from_sandbox_config carries
SandboxConfig.ring over. Sessions without a ring, or without
agent-hypervisor installed, are unchanged.

Regression tests cover the carried-over ring, the Ring 3 denial, the
tripped breaker, a permitted Ring 2 call and the no-ring case, all
through create_session with no state injected afterwards.

Signed-off-by: Raunak Bhagate <[REDACTED_EMAIL]>

* docs(changelog): reference the Hyperlight ring gate issue

Signed-off-by: Raunak Bhagate <[REDACTED_EMAIL]>

---------

Si

**File**: `CHANGELOG.md` (modified, +1/-0)
```diff
@@ -64,6 +64,7 @@ and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0
 - **`agent-hypervisor` `HypervisorEventBus.query(limit=0)` returns no events.** `query` kept the last `limit` events with `results[-limit:]`, and `results[-0:]` is the whole list, so `limit=0` returned every matching event, and a negative limit such as `-2` returned all but the two oldest. The same happened through `GET /api/v1/events?limit=...`. `limit=0` now returns an empty list, a negative limit raises `ValueError`, and the endpoint rejects a negative `limit` with a 422 validation error.
 - **`agent-marketplace` accepts a Copilot or Claude `plugin.json` whose `author` is an object.** `adapt_to_canonical` copied `author` into `PluginManifest` as given, so an author written as an object (`{"name": "...", "email": "..."}`, the form Claude Code plugin manifests use) or as `null` raised a pydantic `ValidationError`. `agentmesh plugin verify` and `plugin evaluate` catch only `MarketplaceError`, so they crashed with a traceback instead of reporting the manifest. An author object now gives its `name`, or its `email` when it has no name, `null` is treated like a missing author (`"unknown"`), and any other value the canonical manifest rejects raises `MarketplaceError` ("Invalid copilot manifest: ...").
 - **`agent-os` `retry` rejects `max_attempts` below 1 and a negative `backoff_base`.** With `max_attempts=0` the decorated function was never called, and each call raised `TypeError: exceptions must derive from BaseException` from the wrapper's `raise last_exc` on `None`. A negative `backoff_base` gave a negative delay, so the first retry raised `ValueError: sleep length must be non-negative` in place of the exception being retried. `retry` now raises `ValueError` for both when the decorator is created.
+- **`HyperLightSandboxProvider` now enforces the session's execution ring in `execute_code`.** `create_session` stored the session's `HyperlightConfig`, which had no `ring` field, so `execute_code` always read the ring as `None` and skipped the ring subprocess gate and the `RingBreachDetector`. A session created with `SandboxConfig(ring=RING_3_SANDBOX)` therefore ran code that the Docker and ACA providers refuse, and its calls were never recorded for breach detection. `HyperlightConfig` now carries `ring` over from `SandboxConfig`, so a Hyperlight session whose ring denies subprocess execution raises `PermissionError` before the guest runs, and a tripped circuit breaker blocks further calls, as on the other two providers. Sessions created without a ring, or without `agent-hypervisor` installed, are unchanged (#4569).
 
 ### Added
 - **policy-engine: the host default policy dispatcher runs Cedar policies.** The default now routes each policy invocation by engine inside the host itself, so Cargo feature unification cannot change where a policy runs. Rego always goes to the OPA dispatcher AGT selects, keeping its executable selection and bundle behavior, and fails closed without an OPA executable even when another crate in the build enables `agent-control-spec/rego` (in-process regorus). Cedar always goes to the core's built-in in-process evaluator. Hosts that bind the Rust host SDK, the C ABI (`acs_builder_enable_default_policy_dispatcher`) or the Python, Node and .NET defaults can run Cedar-only and mixed Rego and Cedar manifests, with Cedar needing no OPA and the Rego part of a manifest still needing it. Engines other than Rego and Cedar are still rejected up front (#4275).
```

**File**: `agent-governance-python/agent-sandbox/src/agent_sandbox/hyperlight_provider/config.py` (modified, +11/-1)
```diff
@@ -16,6 +16,8 @@
 from __future__ import annotations
 
 from dataclasses import dataclass, field
+from typing import Any
+
 from agent_sandbox.sandbox_provider import SandboxConfig
 
 # Upstream backend identifiers. Kept as plain strings (not an Enum) to
@@ -54,6 +56,11 @@ class HyperlightConfig:
     env_vars:
         Optional host-side environment exposed to the guest where the
         backend supports it. Ignored on backends that have no env model.
+    ring:
+        Hypervisor execution ring the session is pinned to, carried over
+        from ``SandboxConfig.ring``. ``execute_code`` reads it from the
+        stored session config to run the ring subprocess gate and the
+        breach detector; ``None`` means no ring gate applies.
     """
 
     backend: str = "wasm"
@@ -64,6 +71,7 @@ class HyperlightConfig:
     input_dir: str | None = None
     output_dir: str | None = None
     env_vars: dict[str, str] = field(default_factory=dict)
+    ring: Any = None  # ExecutionRing | None; typed as Any to avoid hard dep
 
     def __post_init__(self) -> None:
         if self.backend not in _VALID_BACKENDS:
@@ -94,7 +102,8 @@ def from_sandbox_config(
 
         Resource limits (``memory_mb``, ``timeout_seconds``) become
         upstream heap / max-execution-time. ``cpu_limit`` is dropped
-        because Hyperlight pins one vCPU per micro-VM.
+        because Hyperlight pins one vCPU per micro-VM. ``ring`` is
+        carried over unchanged so the session keeps its ring gate.
         """
         return cls(
             backend=backend,
@@ -105,4 +114,5 @@ def from_sandbox_config(
             input_dir=cfg.input_dir,
             output_dir=cfg.output_dir,
             env_vars=dict(cfg.env_vars),
+            ring=cfg.ring,
         )
```

**File**: `agent-governance-python/agent-sandbox/tests/test_ring_enforcement_wiring.py` (modified, +129/-0)
```diff
@@ -448,6 +448,22 @@ def test_hypervisor_not_installed_is_skipped_gracefully(self):
 # ---------------------------------------------------------------------------
 
 
+def _ring_modules(enforcer, detector):
+    """Fake ``hypervisor`` modules for ``patch.dict("sys.modules", ...)``."""
+    return {
+        "hypervisor.rings.enforcer": SimpleNamespace(
+            RingEnforcer=lambda: enforcer,
+            ResourceType=SimpleNamespace(SUBPROCESS="subprocess"),
+        ),
+        "hypervisor.rings.breach_detector": SimpleNamespace(
+            RingBreachDetector=lambda: detector,
+        ),
+        "hypervisor.models": SimpleNamespace(
+            ExecutionRing=SimpleNamespace(RING_3_SANDBOX=RING_3_SANDBOX),
+        ),
+    }
+
+
 def _make_hyperlight_provider():
     """Return a HyperLightSandboxProvider with SDK and ring internals mocked."""
     try:
@@ -538,3 +554,116 @@ def stop(self, join_timeout=None):
         # sandbox.allow_domain should NOT have been called since net was cleared
         fake_sandbox.allow_domain.assert_not_called()
         assert h.status == SessionStatus.READY
+
+    # -- execute_code gate (the session config must keep the ring) ----------
+
+    @staticmethod
+    def _create_session(provider, cfg, enforcer, detector):
+        """Create a Hyperlight session through the public API.
+
+        Returns ``(handle, fake_sandbox)``. Nothing is injected into the
+        provider afterwards, so these tests fail if ``create_session``
+        does not leave the ring where ``execute_code`` looks for it.
+        """
+        fake_sandbox = MagicMock()
+        fake_sandbox.run.return_value = SimpleNamespace(
+            stdout="ran", stderr="", exit_code=0
+        )
+        provider._build_sandbox = lambda hl_cfg: fake_sandbox
+        provider._safe_drop = MagicMock()
+
+        class _SyncWorker:
+            def __init__(self, name=""):
+                self.name = name
+
+            def start(self):
+                pass
+
+            def submit_and_wait(self, fn, *args, **kwargs):
+                return fn(*args, **kwargs)
+
+            def stop(self, join_timeout=None):
+                pass
+
+        with patch(
+            "agent_sandbox.hyperlight_provider.provider._SandboxWorker",
+            _SyncWorker,
+        ), patch.dict("sys.modules", _ring_modules(enforcer, detector)):
+            handle = provider.create_session("agent1", config=cfg)
+        return handle, fake_sandbox
+
+    def test_session_config_keeps_ring(self):
+        """HyperlightConfig must carry SandboxConfig.ring over."""
+        from agent_sandbox.hyperlight_provider.config import HyperlightConfig
+
+        hl_cfg = HyperlightConfig.from_sandbox_config(
+            SandboxConfig(ring=RING_3_SANDBOX)
+        )
+        assert hl_cfg.ring is RING_3_SANDBOX
+        assert HyperlightConfig.from_sandbox_config(SandboxConfig()).ring is None
+
+    def test_execute_code_ring3_subprocess_denied(self):
+        """execute_code must raise PermissionError for a Ring 3 session."""
+        provider = _make_hyperlight_provider()
+        enforcer = _FakeRingEnforcer()
+        detector = _FakeBreachDetector()
+        h, fake_sandbox = self._create_session(
+            provider, SandboxConfig(ring=RING_3_SANDBOX), enforcer, detector
+        )
+
+        with patch.dict("sys.modules", _ring_modules(enforcer, detector)):
+            with pytest.raises(PermissionError, match="[Rr]ing"):
+                provider.execute_code("agent1", h.session_id, "print('x')")
+
+        # The guest never ran and the breach detector saw the attempt.
+        fake_sandbox.run.assert_not_called()
+        assert detector.calls == [
+            ("agent1", h.session_id, RING_3_SANDBOX, RING_3_SANDBOX)
+        ]
+
+    def test_circuit_breaker_tripped_blocks_execute(self):
+        """A tripped breaker must block execute_code even when the ring allows it."""
+        provider = _make_hyperlight_provider()
+        enforcer = _FakeRingEnforcer()
+        detector = _FakeBreachDetector()
+        h, fake_sandbox = self._create_session(
+            provider, SandboxConfig(ring=RING_2_STANDARD), enforcer, detector
+        )
+        detector.trip(h.agent_id, h.session_id)
+
+        with patch.dict("sys.modules", _ring_modules(enforcer, detector)):
+            with pytest.raises(PermissionError, match="[Cc]ircuit"):
+                provider.execute_code("agent1", h.session_id, "print('x')")
+
+        fake_sandbox.run.assert_not_called()
+
+    def test_execute_code_ring2_permitted(self):
+        """A Ring 2 session passes the gate, runs, and is recorded."""
+        provider = _make_hyperlight_provider()
+        enforcer = _FakeRingEnforcer()
+        detector = _FakeBreachDetector()
+        h, fake_sandbox = self._create_session(
+            provider, SandboxConfig(ring=RING_2_STANDARD), enforcer, detector
+        )
+
+        with patch.dict("sys.modules", _ring_modules(enforcer, detector)):
+      
```

---

### Incident Patch 3: `c80f7654` (2026-12-10)
**Commit Message**: fix(agent-sandbox): refuse the ACA session when the egress policy cannot be applied (#4563)

ACASandboxProvider.create_session applies the egress policy after the
Azure sandbox exists. A failing set_egress_policy call was caught and
logged as a warning, and the sandbox was still registered and returned
as READY. A sandbox with no policy keeps Azure's default-allow egress,
so a session requested as deny-all or allowlisted could run code with
unrestricted outbound network access.

create_session now deletes the sandbox and raises RuntimeError when the
policy cannot be applied. If the delete fails too, the sandbox ID is
logged at error level so it can be removed manually. Sessions created
with network_default="allow" make no egress API call and are unchanged.

The test that asserted the old behaviour is replaced by regression
tests for the allowlist and default deny-all cases, the failed-cleanup
case, and the unaffected network_default="allow" case. The design doc
and changelog describe the new failure behaviour.

Signed-off-by: Raunak Bhagate <[REDACTED_EMAIL]>

**File**: `CHANGELOG.md` (modified, +1/-0)
```diff
@@ -16,6 +16,7 @@ and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0
 - **`agent-os`: `agentos check --staged` now checks staged files with non-ASCII names.** `cmd_check` and `PolicyChecker.check_staged_files` read the staged file list from `git diff --cached --name-only` in text mode. With git's default `core.quotepath=true` a name such as `設定.py` came back as `"\350\250\255\345\256\232.py"`, which does not exist on disk, so the file was reported as "File not found" and not checked. With `core.quotepath=false` set, the UTF-8 output was decoded with the ANSI code page, which raised `UnicodeDecodeError` on Windows with a CJK code page. Both git calls now run with `-c core.quotepath=false` and decode the output as UTF-8.
 - **`agent-os`: OpenAI Agents governance hooks now see tool-call arguments.** `GovernanceRunHooks.on_tool_start` read `tool.args`, which an OpenAI Agents SDK `FunctionTool` does not have, while `on_tool_end` supplied empty arguments, so policies could not inspect the model-supplied arguments at either point for a `FunctionTool`. The hooks now read the arguments from `context.tool_arguments` (decoding JSON objects and keeping custom-tool or non-object input as text under `input`) and correlate pre- and post-tool checks by the SDK `tool_call_id`.
 - **Conversation guardian no longer misses patterns hidden behind invisible characters (#4124).** Zero-width characters, soft hyphens, variation selectors and similar code points inserted inside a word let an escalation or offensive phrase pass the `agent-os` conversation guardian unchanged. The detectors now run over normalized views of each message with those characters removed, so the same phrases are caught at the same scores, while emoji, right-to-left and CJK text score as before.
+- **`ACASandboxProvider.create_session` no longer returns a session when the egress policy could not be applied.** A failing `SandboxClient.set_egress_policy` call was only logged as a warning, and the sandbox, which Azure creates with default-allow egress, was registered and returned as `READY`. A session configured for deny-all or allowlisted egress could therefore run code with unrestricted outbound network access. The provider now deletes that sandbox and raises `RuntimeError`; if the delete fails as well, the sandbox ID is logged at error level for manual cleanup. Sessions created with `network_default="allow"` make no egress API call and behave as before.
 - **Python `AgentControl.run_tool` no longer runs the tool when the manifest does not bind `post_tool_call`.** With `pre_tool_call` bound and `post_tool_call` not, `run_tool` (and so `protect_tool` and the MCP, LangChain, Semantic Kernel and Foundry adapters) executed the tool and only then raised `AgentControlBlocked` for `post_tool_call` with `runtime_error:intervention_point_unknown`, so the side effect happened while the caller was told the call was blocked, and a retry could repeat it. In enforce mode `run_tool` now checks, once the pre-check permits the call, that `post_tool_call` is bound in the merged manifest (a parent of an `extends` chain counts) and raises the same block with the same verdict and reason before calling the tool; a reserved tool-call budget slot is released. The fail-closed rule for an unbound point is unchanged. A custom runtime client that does not expose `policy_labels` keeps the previous order. The `run_tool` and `protect_tool` docstrings, the Python SDK README, the quickstart and the tutorial now say both points must be bound (#4424).
 - **Hypervisor command denylist no longer misses a denied command written without a space, by path or quoted.** `RingEnforcer.check_command` compared the first whitespace-separated token against `DENIED_COMMANDS` after stripping only trailing `;&|`, so `curl;rm -rf /`, `curl&&id`, `|curl`, `/usr/bin/curl`, `./bash`, `"curl"` and `\curl` were all reported as allowed, as were `curl>out`, `(curl x)`, `` `curl x` ``, `$(curl x)`, `{ curl; }`, `$'curl'`, `>out curl` and `>"my file" curl`. The command now has redirections dropped together with their targets (`>out`, `2>&1`, `< /dev/null`, and quoted or escaped targets such as `>"my file"` or `>a\ b`), then has shell quotes (including `$'...'` and `$"..."`) and backslashes removed, is split at whitespace, `;`, `&`, `|`, `<`, `>`, `(`, `)` and backticks, skips a leading `{`, `!` or `$(`, and the first command is reduced to its executable name before matching. A token made only of control operators, or a redirection to an empty file name (`>"" curl`), is denied as having no executable name instead of being allowed.
 - **Hypervisor command denylist no longer misses a denied command after a variable assignment or a wrapper.** `RingEnforcer.check_command` took the first word as the executable, so `FOO=x curl`, `env -i curl`, `exec curl`, `nohup curl`, `nice -n 5 curl`, `timeout 5 curl`, `command curl` and `time curl` were checked as `FOO=x`, `env`, `exec` and so on and allowed, 
```

**File**: `agent-governance-python/agent-sandbox/src/agent_sandbox/aca_sandbox_provider/aca_sandbox_provider.py` (modified, +28/-9)
```diff
@@ -433,14 +433,10 @@ def _apply_egress_policy(
                     {"pattern": h, "action": "Allow"} for h in hosts
                 ],
             }
-        try:
-            sb_client.set_egress_policy(policy)
-        except Exception as exc:
-            sandbox_id = getattr(sb_client, "sandbox_id", "<unknown>")
-            logger.warning(
-                "Failed to apply egress policy on sandbox '%s': %s",
-                sandbox_id, exc,
-            )
+        # No try/except here on purpose: a sandbox whose deny policy was not
+        # applied keeps Azure's default-allow egress, so the caller
+        # (``create_session``) must see the failure and refuse the session.
+        sb_client.set_egress_policy(policy)
 
     # ------------------------------------------------------------------
     # SandboxProvider interface
@@ -574,7 +570,30 @@ def create_session(
             )
 
         # Apply an explicit egress policy for every session. Defaults deny.
-        self._apply_egress_policy(sb_client, allow_hosts, net_default)
+        # Fail closed: if the policy cannot be applied the sandbox still has
+        # Azure's default-allow egress, so it must not be handed out. Delete
+        # it and refuse the session instead of returning it as READY.
+        try:
+            self._apply_egress_policy(sb_client, allow_hosts, net_default)
+        except Exception as exc:
+            with self._state_lock:
+                self._ring_enforcers.pop((agent_id, 'pending'), None)
+                self._ring_breach_detectors.pop((agent_id, 'pending'), None)
+            try:
+                sb_client.delete()
+            except Exception as delete_exc:
+                logger.error(
+                    "Failed to delete Azure sandbox '%s' for agent '%s' after "
+                    "its egress policy could not be applied; it may still be "
+                    "running with unrestricted egress and must be removed "
+                    "manually: %s",
+                    sandbox_id, agent_id, delete_exc,
+                )
+            raise RuntimeError(
+                f"Failed to apply egress policy on Azure sandbox "
+                f"'{sandbox_id}' for agent '{agent_id}'; the sandbox was not "
+                f"made available: {exc}"
+            ) from exc
 
         session_id = sandbox_id
         key = (agent_id, session_id)
```

**File**: `agent-governance-python/agent-sandbox/tests/test_azure_sandbox.py` (modified, +61/-5)
```diff
@@ -536,13 +536,69 @@ def test_network_default_allow_skips_egress_api_call(self, provider, fake_sdk):
         provider.create_session("agent-1", config=config)
         fake_sdk.default_sandbox.set_egress_policy.assert_not_called()
 
-    def test_egress_policy_failure_is_logged_not_raised(self, provider, fake_sdk):
-        fake_sdk.default_sandbox.set_egress_policy.side_effect = RuntimeError(
-            "egress 5xx"
-        )
+    def test_egress_policy_failure_refuses_session(self, provider, fake_sdk):
+        # A sandbox whose deny policy was not applied keeps Azure's
+        # default-allow egress, so it must never be returned as READY.
+        sb = fake_sdk.default_sandbox
+        sb.set_egress_policy.side_effect = RuntimeError("egress 5xx")
         config = _make_config(network_allowlist=["pypi.org"])
-        handle = provider.create_session("agent-1", config=config)
+
+        with pytest.raises(RuntimeError, match="egress policy") as excinfo:
+            provider.create_session("agent-1", config=config)
+
+        assert "egress 5xx" in str(excinfo.value)
+        # The unrestricted sandbox is torn down and never registered.
+        sb.delete.assert_called_once()
+        assert provider._sandboxes == {}
+        assert (
+            provider.get_session_status("agent-1", "sb-abc123")
+            == SessionStatus.DESTROYED
+        )
+        with pytest.raises(RuntimeError, match="No active session"):
+            provider.execute_code("agent-1", "sb-abc123", "print(1)")
+        sb.exec.assert_not_called()
+
+    def test_default_deny_all_egress_failure_refuses_session(
+        self, provider, fake_sdk
+    ):
+        # Same guarantee with no config at all: the default is deny-all.
+        sb = fake_sdk.default_sandbox
+        sb.set_egress_policy.side_effect = RuntimeError("egress 5xx")
+
+        with pytest.raises(RuntimeError, match="egress policy"):
+            provider.create_session("agent-1")
+
+        sb.delete.assert_called_once()
+        assert provider._sandboxes == {}
+
+    def test_egress_failure_still_raises_when_cleanup_fails(
+        self, provider, fake_sdk, caplog
+    ):
+        sb = fake_sdk.default_sandbox
+        sb.set_egress_policy.side_effect = RuntimeError("egress 5xx")
+        sb.delete.side_effect = RuntimeError("delete 5xx")
+
+        with caplog.at_level("ERROR"):
+            with pytest.raises(RuntimeError, match="egress policy"):
+                provider.create_session("agent-1")
+
+        assert provider._sandboxes == {}
+        # The operator is told which sandbox was left behind.
+        assert "sb-abc123" in caplog.text
+        assert "removed manually" in caplog.text
+
+    def test_network_default_allow_is_unaffected_by_egress_api(
+        self, provider, fake_sdk
+    ):
+        # Explicit opt-in to unrestricted egress makes no policy call, so a
+        # broken egress API cannot block it.
+        sb = fake_sdk.default_sandbox
+        sb.set_egress_policy.side_effect = RuntimeError("egress 5xx")
+        handle = provider.create_session(
+            "agent-1", config=_make_config(network_default="allow")
+        )
         assert handle.status == SessionStatus.READY
+        sb.delete.assert_not_called()
 
     def test_egress_falls_back_to_dict_when_typed_models_missing(
         self, provider, fake_sdk, monkeypatch
```

**File**: `docs/proposals/AZURE-SANDBOX-ISOLATION-DESIGN.md` (modified, +7/-3)
```diff
@@ -35,9 +35,13 @@ Unrestricted egress requires `network_enabled=True` and
 ## Failure behavior
 
 Invalid agent IDs, unavailable SDKs, provisioning failures, missing sandbox
-IDs, runtime denials, and static code-scan denials fail before execution. Azure
-egress API failures are logged because the sandbox may already exist, while
-the default requested state remains deny.
+IDs, runtime denials, and static code-scan denials fail before execution. An
+Azure egress API failure also fails session creation: the sandbox already
+exists at that point with Azure's default-allow egress, so the provider deletes
+it and raises instead of returning a session whose requested deny policy was
+never applied. If that delete fails too, the sandbox ID is logged at error
+level so it can be removed manually. Sessions that opt in to unrestricted
+egress (`network_default="allow"`) make no egress API call and are unaffected.
 
 ## Related implementation
 
```

#### Recent Merged Pull Requests:
- **PR #4709** (2026-12-08): chore(deps): Bump cross-spawn from 7.0.6 to 7.1.2 in /agent-governance-python/agent-mesh/packages/mcp-proxy (@dependabot[bot])
- **PR #4708** (2026-12-08): chore(deps-dev): Bump cross-spawn from 7.0.6 to 7.1.2 in /agent-governance-python/agentmesh-integrations/mastra-agentmesh (@dependabot[bot])
- **PR #4707** (2026-12-08): chore(deps-dev): Bump cross-spawn from 7.0.6 to 7.1.2 in /agent-governance-typescript (@dependabot[bot])
- **PR #4705** (2026-12-08): chore(deps): Bump ws from 8.21.0 to 8.23.0 in /agent-governance-typescript/agent-os-vscode (@dependabot[bot])
- **PR #4704** (2026-12-08): chore(deps-dev): Update uvicorn requirement from <1.0,>=0.54.0 to >=0.55.0,<1.0 in /agent-governance-python/agent-sre (@dependabot[bot])
- **PR #4703** (2026-12-08): chore(deps-dev): Update uvicorn requirement from <1.0,>=0.54.0 to >=0.55.0,<1.0 in /agent-governance-python/agent-os (@dependabot[bot])

---

## 3. Empirical Evidence & Compliance Certification
- **Evidence Provenance**: Fetched directly from verified official GitHub REST API.
- **Zero Disk Footprint**: 0 bytes of unnecessary repository bloat stored locally.
- **TOS & Free-Tier Adherence**: Request pace complied with public API guidelines without fee, penalty, or unauthorized scraping.

---

## 4. Promotion & Integration Status
- **Status**: HARVESTED_DEEP_FORENSIC
- **Master Brain Sync**: Auto-committed to local/remote Master Brain repository.


---

## 6. Net-New Universal Engineering Rules (Candidates for Master Brain)

## X. agentmesh/identity): guard AgentIdentity.Verify against bad key length

**RULE**:
When implementing operations in `agent-governance-golang/packages/agentmesh/identity.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in microsoft/agent-governance-toolkit. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `49bf7eed`: agentmesh/identity): guard AgentIdentity.Verify against bad key length. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Python data structures, boundary deserialization, API parsing, or resource lifecycles matching `agent-governance-golang/packages/agentmesh/identity.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
// Verified production-grade fix pattern:
// Copyright (c) Microsoft Corporation.
// Licensed under the MIT License.

//
// The public key length is validated first because ed25519.Verify panics on a
// key that is not exactly ed25519.PublicKeySize bytes. Identities rehydrated
// via FromJSON carry an attacker-influenced public key of arbitrary length, so
// a malformed key must fail verification rather than crash the process. This
// mirrors the guard already present in TrustManager.VerifyPeer.
	if len(a.PublicKey) != ed25519.PublicKeySize {
		return false
	}
```

**NEGATIVE CONSTRAINT**:
```python
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `49bf7eed` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

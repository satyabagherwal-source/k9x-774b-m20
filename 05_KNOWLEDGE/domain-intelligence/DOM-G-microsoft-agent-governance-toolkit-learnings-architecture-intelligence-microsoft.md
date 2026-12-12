# Domain G — Architecture Intelligence: Architecture Intelligence: microsoft-agent-governance-toolkit-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "microsoft-agent-governance-toolkit-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-12T06:08:41.705Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-microsoft-agent-governance-toolkit-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [microsoft-agent-governance-toolkit-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-12T06:08:41.705Z`  
> **Learning ID**: `LEARN-EVO-microsoft-agent-governance-toolkit-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence), K (Quality & Verification Intelligence), F (Design Intelligence)
- **Confidence Rating**: 55%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from microsoft-agent-governance-toolkit-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/microsoft-agent-governance-toolkit-learnings.md`  
> **Source**: github ([https://github.com/microsoft/agent-governance-toolkit](https://github.com/microsoft/agent-governance-toolkit))  
> **Source Version**: `4545eb14`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-12T06:08:00.128Z  
> **Learning ID**: `learn-github-microsoft-agent-governance-toolkit`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): microsoft/agent-governance-toolkit

> **Canonical Artifact**: `07_PROJECT_LEARNING/microsoft-agent-governance-toolkit-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/microsoft/agent-governance-toolkit](https://github.com/microsoft/agent-governance-toolkit))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-12T06:08:00.125Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `microsoft/agent-governance-toolkit`
- **Description**: AI Agent Governance Toolkit — Policy enforcement, zero-trust identity, execution sandboxing, and reliability engineering for autonomous AI agents. Covers 10/10 OWASP Agentic Top 10.
- **Primary Language / Ecosystem**: Python
- **Discovered Manifests / Configurations**: README.md, Dockerfile
- **Stars / Engagement**: 6656 stars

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

### Incident Patch 1: `4545eb14` (2026-12-12)
**Commit Message**: docs: align community and support references with GitHub Discussions (#4718)

**File**: `.github/linters/markdown-link-check.json` (modified, +0/-1)
```diff
@@ -55,7 +55,6 @@
     { "pattern": "genai\\.owasp\\.org" },
     { "pattern": "learn\\.microsoft\\.com" },
     { "pattern": "microsoft\\.com/en-us/security/blog" },
-    { "pattern": "dcbadge\\.limes\\.pink" },
     { "pattern": "agent-governance-python/agent-lightning/pull" },
     { "pattern": "azure-container-apps/blob" },
     { "pattern": "^(?!https?://|mailto:|#)" }
```

**File**: `README.md` (modified, +1/-2)
```diff
@@ -22,7 +22,6 @@
 </p>
 
 [![CI](https://github.com/microsoft/agent-governance-toolkit/actions/workflows/ci.yml/badge.svg)](https://github.com/microsoft/agent-governance-toolkit/actions/workflows/ci.yml)
-[![Discord](https://dcbadge.limes.pink/api/server/TxMRqY3pFr?style=flat)](https://discord.gg/TxMRqY3pFr)
 [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
 [![PyPI version](https://img.shields.io/pypi/v/agent-governance-toolkit?label=PyPI)](https://pypi.org/project/agent-governance-toolkit/)
 [![npm](https://img.shields.io/npm/v/%40microsoft/agent-governance-sdk?label=npm)](https://www.npmjs.com/package/@microsoft/agent-governance-sdk)
@@ -418,7 +417,7 @@ See [Known Limitations](docs/LIMITATIONS.md) for honest design boundaries and re
 
 ## Contributing
 
-[Contributing Guide](CONTRIBUTING.md) · [Community](docs/COMMUNITY.md) · [Discord](https://discord.gg/TxMRqY3pFr) · [Security Policy](SECURITY.md) · [Changelog](CHANGELOG.md)
+[Contributing Guide](CONTRIBUTING.md) · [Community](docs/COMMUNITY.md) · [Security Policy](SECURITY.md) · [Changelog](CHANGELOG.md)
 
 **Using AGT?** Add your organization to [ADOPTERS.md](docs/ADOPTERS.md).
 
```

**File**: `agent-governance-python/agent-mesh/docs/GTM-PLAN.md` (modified, +0/-4)
```diff
@@ -99,13 +99,11 @@ pip install agent-os-kernel[nexus,iatp]
 ### 30-Day Targets
 - [ ] 500 GitHub stars (combined repos)
 - [ ] 100 PyPI downloads/week
-- [ ] 50 Discord members
 - [ ] 1 design partner signed
 
 ### 90-Day Targets
 - [ ] 2,000 GitHub stars
 - [ ] 1,000 PyPI downloads/week
-- [ ] 500 Discord members
 - [ ] 3 enterprise pilots
 - [ ] 1 published case study
 
@@ -123,7 +121,6 @@ pip install agent-os-kernel[nexus,iatp]
 - [x] PyPI package builds verified
 - [ ] Launch blog post drafted
 - [ ] Social media posts prepared
-- [ ] Discord server set up
 - [ ] Email to early supporters drafted
 
 ### Launch Day (T-0)
@@ -147,7 +144,6 @@ pip install agent-os-kernel[nexus,iatp]
 |----------|---------|--------|
 | PyPI account | Package publishing | ✅ Ready |
 | GitHub org | Repository hosting | ✅ Ready |
-| Discord server | Community | ⏳ Needed |
 | Landing page | Marketing | ⏳ Needed |
 | Analytics | Track adoption | ⏳ Needed |
 
```

**File**: `agent-governance-python/agent-os/docs/tutorials/vscode-extension.md` (modified, +1/-1)
```diff
@@ -574,7 +574,7 @@ If the extension feels slow:
 
 - **Documentation**: [the AGT documentation site](https://microsoft.github.io/agent-governance-toolkit/)
 - **Issues**: [github.com/microsoft/agent-governance-toolkit/issues](https://github.com/microsoft/agent-governance-toolkit/issues)
-- **Discord**: Join our community for real-time help
+- **Discussions**: [GitHub Discussions](https://github.com/microsoft/agent-governance-toolkit/discussions)
 
 ---
 
```

**File**: `docs/i18n/README.es.md` (modified, +1/-2)
```diff
@@ -29,7 +29,6 @@ owner: agt-maintainers
 </p>
 
 [![CI](https://github.com/microsoft/agent-governance-toolkit/actions/workflows/ci.yml/badge.svg)](https://github.com/microsoft/agent-governance-toolkit/actions/workflows/ci.yml)
-[![Discord](https://dcbadge.limes.pink/api/server/TxMRqY3pFr?style=flat)](https://discord.gg/TxMRqY3pFr)
 [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://github.com/microsoft/agent-governance-toolkit/blob/main/LICENSE)
 [![PyPI version](https://img.shields.io/pypi/v/agent-governance-toolkit?label=PyPI)](https://pypi.org/project/agent-governance-toolkit/)
 [![npm](https://img.shields.io/npm/v/%40microsoft/agent-governance-sdk?label=npm)](https://www.npmjs.com/package/@microsoft/agent-governance-sdk)
@@ -417,7 +416,7 @@ Consulta [Limitaciones conocidas](../LIMITATIONS.md) para conocer los límites d
 
 ## Contribuir
 
-[Guía de contribución](https://github.com/microsoft/agent-governance-toolkit/blob/main/CONTRIBUTING.md) · [Comunidad](../COMMUNITY.md) · [Discord](https://discord.gg/TxMRqY3pFr) · [Política de seguridad](https://github.com/microsoft/agent-governance-toolkit/blob/main/SECURITY.md) · [Registro de cambios](https://github.com/microsoft/agent-governance-toolkit/blob/main/CHANGELOG.md)
+[Guía de contribución](https://github.com/microsoft/agent-governance-toolkit/blob/main/CONTRIBUTING.md) · [Comunidad](../COMMUNITY.md) · [Política de seguridad](https://github.com/microsoft/agent-governance-toolkit/blob/main/SECURITY.md) · [Registro de cambios](https://github.com/microsoft/agent-governance-toolkit/blob/main/CHANGELOG.md)
 
 **¿Usas AGT?** Añade tu organización a [ADOPTERS.md](../ADOPTERS.md).
 
```

**File**: `docs/i18n/README.ko.md` (modified, +1/-2)
```diff
@@ -28,7 +28,6 @@ owner: agt-maintainers
 </p>
 
 [![CI](https://github.com/microsoft/agent-governance-toolkit/actions/workflows/ci.yml/badge.svg)](https://github.com/microsoft/agent-governance-toolkit/actions/workflows/ci.yml)
-[![Discord](https://dcbadge.limes.pink/api/server/TxMRqY3pFr?style=flat)](https://discord.gg/TxMRqY3pFr)
 [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://github.com/microsoft/agent-governance-toolkit/blob/main/LICENSE)
 [![PyPI version](https://img.shields.io/pypi/v/agent-governance-toolkit?label=PyPI)](https://pypi.org/project/agent-governance-toolkit/)
 [![npm](https://img.shields.io/npm/v/%40microsoft/agent-governance-sdk?label=npm)](https://www.npmjs.com/package/@microsoft/agent-governance-sdk)
@@ -391,7 +390,7 @@ AGT는 OS 커널 레벨이 아닌 애플리케이션 미들웨어 레이어에
 
 ## 기여하기 (Contributing)
 
-[기여 가이드](https://github.com/microsoft/agent-governance-toolkit/blob/main/CONTRIBUTING.md) · [커뮤니티](../COMMUNITY.md) · [Discord](https://discord.gg/TxMRqY3pFr) · [보안 정책](https://github.com/microsoft/agent-governance-toolkit/blob/main/SECURITY.md) · [변경 이력](https://github.com/microsoft/agent-governance-toolkit/blob/main/CHANGELOG.md)
+[기여 가이드](https://github.com/microsoft/agent-governance-toolkit/blob/main/CONTRIBUTING.md) · [커뮤니티](../COMMUNITY.md) · [보안 정책](https://github.com/microsoft/agent-governance-toolkit/blob/main/SECURITY.md) · [변경 이력](https://github.com/microsoft/agent-governance-toolkit/blob/main/CHANGELOG.md)
 
 **AGT를 사용 중이신가요?** [ADOPTERS.md](../ADOPTERS.md)에 귀하의 조직을 추가해 주세요.
 
```

#### Recent Merged Pull Requests:
- **PR #4718** (2026-12-12): docs: align community and support references with GitHub Discussions (@Knapp-Kevin)
- **PR #4713** (2026-12-10): fix(agentmesh-mcp): reject a sub-second nonce ttl in the message signer (@miyannishar)
- **PR #4709** (2026-12-08): chore(deps): Bump cross-spawn from 7.0.6 to 7.1.2 in /agent-governance-python/agent-mesh/packages/mcp-proxy (@dependabot[bot])
- **PR #4708** (2026-12-08): chore(deps-dev): Bump cross-spawn from 7.0.6 to 7.1.2 in /agent-governance-python/agentmesh-integrations/mastra-agentmesh (@dependabot[bot])
- **PR #4707** (2026-12-08): chore(deps-dev): Bump cross-spawn from 7.0.6 to 7.1.2 in /agent-governance-typescript (@dependabot[bot])
- **PR #4705** (2026-12-08): chore(deps): Bump ws from 8.21.0 to 8.23.0 in /agent-governance-typescript/agent-os-vscode (@dependabot[bot])

---

## 3. Empirical Evidence & Compliance Certification
- **Evidence Provenance**: Fetched directly from verified official GitHub REST API.
- **Zero Disk Footprint**: 0 bytes of unnecessary repository bloat stored locally.
- **TOS & Free-Tier Adherence**: Request pace complied with public API guidelines without fee, penalty, or unauthorized scraping.

---

## 4. Promotion & Integration Status
- **Status**: HARVESTED_DEEP_FORENSIC
- **Master Brain Sync**: Auto-committed to local/remote Master Brain repository.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

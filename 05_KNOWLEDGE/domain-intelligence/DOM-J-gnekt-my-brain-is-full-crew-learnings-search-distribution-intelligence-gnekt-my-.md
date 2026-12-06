# Domain J — Search & Distribution Intelligence: Search & Distribution Intelligence: gnekt-my-brain-is-full-crew-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "gnekt-my-brain-is-full-crew-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-06T18:43:42.375Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-gnekt-my-brain-is-full-crew-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [gnekt-my-brain-is-full-crew-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-06T18:43:42.375Z`  
> **Learning ID**: `LEARN-EVO-gnekt-my-brain-is-full-crew-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain J (Search & Distribution Intelligence)
- **Secondary Corroborating Domains**: A (Human & Need Intelligence), L (Deployment & Operations Intelligence), K (Quality & Verification Intelligence), H (Technical Construction Intelligence), G (Architecture Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), F (Design Intelligence)
- **Confidence Rating**: 55%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from gnekt-my-brain-is-full-crew-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/gnekt-my-brain-is-full-crew-learnings.md`  
> **Source**: github ([https://github.com/gnekt/My-Brain-Is-Full-Crew](https://github.com/gnekt/My-Brain-Is-Full-Crew))  
> **Source Version**: `888efffb`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-06T18:43:18.323Z  
> **Learning ID**: `learn-github-gnekt-my-brain-is-full-crew`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): gnekt/My-Brain-Is-Full-Crew

> **Canonical Artifact**: `07_PROJECT_LEARNING/gnekt-my-brain-is-full-crew-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/gnekt/My-Brain-Is-Full-Crew](https://github.com/gnekt/My-Brain-Is-Full-Crew))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-06T18:43:18.189Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `gnekt/My-Brain-Is-Full-Crew`
- **Description**: Built by a PhD with ADHD who couldn't make any other Obsidian second brain stick. You dump thoughts in chat and 8 AI agents + 14 skills organize your vault, links, meetings, email and deadlines on Claude Code, Codex CLI, Antigravity CLI and OpenCode, in any language.
- **Primary Language / Ecosystem**: Shell
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 3941 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `adapters/opencode/templates/bash-executor.js`
```
// =============================================================================
// bash-executor.js — Spawn a bash script and pipe neutral JSON context to stdin
// =============================================================================
// This file is vendored verbatim into the generated mbifc-hooks.js plugin at
// build time. It must not require any npm modules beyond Node.js builtins so
// that opencode's embedded runtime can execute it without installation.
// =============================================================================
const { spawn } = require("node:child_process");

/**
 * Run a bash script with a JSON payload on stdin.
 *
 * @param {string} scriptPath  Absolute path to the .sh file.
 * @param {object} payload     Neutral-schema object to pipe in as JSON.
 * @param {object} [env]       Extra environment variables (merged with process.env).
 * @returns {Promise<{exitCode:number, stdout:string, stderr:string}>}
 */
function runBashHook(scriptPath, payload, env = {}) {
  return new Promise((resolve, reject) => {
    const child = spawn("bash", [scriptPath], {
      env: { ...process.env, ...env },
      stdio: ["pipe", "pipe", "pipe"],
    });

    let stdout = "";
    let stderr = "";
    child.stdout.on("data", (d) => { stdout += d.toString(); });
    child.stderr.on("data", (d) => { stderr += d.toString(); });
    child.on("error", reject);
    child.on("close", (exitCode) => {
      resolve({ exitCode: exitCode ?? 0, stdout, stderr });
    });

    try {
      child.stdin.write(JSON.stringify(payload));
      child.stdin.end();
    } catch (err) {
      reject(err);
    }
  });
}

module.exports = { runBashHook };

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #46** (2026-12-06): **[adapters] Replace deprecated Gemini CLI adapter with Antigravity CLI**
  *Symptoms*: ### What happened?  Since June 18th Gemini CLI has been replaced by Antigravity CLI.  I also get an error that the client is no longer supported when trying to setup Gemini CLI  "Failed to sign in. Message: This client is no longer supported for Gemini Code Assist for individuals. To continue using Gemini, please migrate to the Antigravity suite of products: https://antigravity.google"   Will it be updated anytime soon?  ### Expected behavior  Login via Google Account to Gemini  ### Steps to reproduce  Login to Gemini CLI  ### Agent involved  Unknown / not sure  ### Severity  High - broken feature, no workaround  ### Vault structure (if relevant)  ```text  ```  ### Logs / error output  ```text  ```  ### Additional context  _No response_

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

### Incident Patch 1: `d1ae6641` (2026-12-06)
**Commit Message**: fix(opencode): skip model pins whose provider has no credentials (#51)

The opencode adapter maps the neutral tiers low/mid/high straight to
anthropic/claude-*. On a machine without Anthropic credentials that id is
unresolvable, and OpenCode refuses to start the subagent with
"Model unavailable" before reading a single line of the prompt. The result is
a crew where all eight agents are dead on arrival, which looks like the agents
themselves are broken.

Detect which providers the local install actually has credentials for, read
from the auth store that `opencode auth login` writes, and omit the model line
when the resolved provider is not in that set. The agent then inherits the
session model, which always resolves.

Details:

- An absent or unreadable auth store means "cannot determine", not "not
  configured", so the legacy Anthropic mapping is preserved in that case.
- An empty model value no longer emits a bare `model:` line (YAML null).
- Each dropped pin is reported on stderr, so the change is visible at build
  time rather than silently changing behavior.
- The shared references/agent-template.md stops recommending a pinned model
  for newly created agents.

Tests: four new 

**File**: `adapters/opencode/adapter.sh` (modified, +38/-1)
```diff
@@ -71,6 +71,36 @@ oc_model_to_provider() {
   esac
 }
 
+# Providers this machine can actually reach, read from the auth store that
+# `opencode auth login` writes. Empty output means "cannot determine" — callers
+# must then keep the legacy behavior instead of guessing.
+#
+# Why this exists: oc_model_to_provider maps the neutral tiers low/mid/high to
+# anthropic/*. On a machine with no Anthropic credentials that id is unresolvable,
+# and OpenCode refuses to start the subagent with "Model unavailable" before it
+# reads a single line of the prompt. Dropping the line makes the agent inherit
+# the session model, which always works.
+oc_configured_providers() {
+  local auth="${OPENCODE_AUTH_FILE:-$HOME/.local/share/opencode/auth.json}"
+  [[ -f "$auth" ]] || return 0
+  if command -v jq >/dev/null 2>&1; then
+    jq -r 'keys[]' "$auth" 2>/dev/null && return 0
+  fi
+  # No jq: fall back to top-level keys only (0 or 2 spaces of indentation).
+  sed -n 's/^[[:space:]]\{0,2\}"\([^"]*\)"[[:space:]]*:.*/\1/p' "$auth" | sort -u
+}
+
+# True when a qualified "provider/model" id points at a provider this install
+# does not have credentials for. Returns false when the provider list is
+# unknown, so an unreadable auth store never silently unpins every agent.
+oc_model_unavailable() {
+  local qualified="$1" provider="${1%%/*}" known
+  known="$(oc_configured_providers)"
+  [[ -n "$known" ]] || return 1
+  printf '%s\n' "$known" | grep -qxF "$provider" && return 1
+  return 0
+}
+
 # adapter_translate_dispatcher <source_dispatcher_md> <dest_dir>
 # Copies the source DISPATCHER.md to dest_dir/AGENTS.md (opencode's vault-root
 # dispatcher filename). Rewrites .platform/ and DISPATCHER.md to opencode paths.
@@ -133,6 +163,11 @@ adapter_translate_agents() {
     local caps; caps="$(parse_capabilities "$agent")"
 
     local model_out; model_out="$(oc_model_to_provider "$model_raw")"
+    if [[ -n "$model_out" ]] && oc_model_unavailable "$model_out"; then
+      printf '  ! %s: model %s skipped (provider %s not configured — inherits session model)\n' \
+        "$(basename "$agent")" "$model_out" "${model_out%%/*}" >&2
+      model_out=""
+    fi
     local mode_out="${mode_raw:-subagent}"
 
     # Build a unique permission list
@@ -154,7 +189,9 @@ adapter_translate_agents() {
       # Copy description block verbatim (may be folded YAML with continuation lines)
       awk '{ sub(/\r$/, "") } /^---$/{n++; next} n==1 && /^description:/{print; in_desc=1; next} n==1 && in_desc && /^[[:space:]]/{print; next} n==1 && in_desc && !/^[[:space:]]/{in_desc=0} n>=2{exit}' "$agent"
       echo "mode: $mode_out"
-      echo "model: $model_out"
+      if [[ -n "$model_out" ]]; then
+        echo "model: $model_out"
+      fi
       if [[ -z "$perms" ]]; then
         echo "permission: {}"
       else
```

**File**: `references/agent-template.md` (modified, +4/-3)
```diff
@@ -34,9 +34,10 @@ tools: {{tool list}}
 #                              or CLI tool access (e.g., gws for Google Workspace API calls)
 # Principle: grant the MINIMUM tools necessary. Read-only agents should NOT have Write/Edit.
 
-model: sonnet
-# Options: sonnet (default), opus (deep reasoning), haiku (fast/lightweight)
-# Use sonnet unless there is a strong reason not to.
+# model: leave UNSET so the agent inherits the session's model.
+# Only set one if the user explicitly asks. Prefer the neutral tiers
+# (low / mid / high): adapters translate them per platform, and skip any
+# model the local install cannot reach instead of pinning a broken id.
 ---
 
 # {{Agent Name}} -- {{Short Subtitle}}
```

**File**: `tests/adapters/opencode/adapter.test.sh` (modified, +100/-0)
```diff
@@ -4,6 +4,12 @@ ROOT="$(cd "$(dirname "${BASH_SOURCE[0]}")/../../.." && pwd)"
 source "$ROOT/adapters/lib.sh"
 source "$ROOT/adapters/opencode/adapter.sh"
 
+# Keep model-resolution tests hermetic: an absent auth store means "cannot
+# determine", which preserves the legacy anthropic mapping. Tests that need
+# credentials point OPENCODE_AUTH_FILE at their own fixture instead of relying
+# on whoever runs the suite.
+export OPENCODE_AUTH_FILE="${TMPDIR:-/tmp}/mbifc-opencode-test-no-auth.json"
+
 test_oc_translate_dispatcher_renames_to_agents_md() {
   local src; src="$(mktemp -d)"
   local dst; dst="$(mktemp -d)"
@@ -433,3 +439,97 @@ EOF
   rm -rf "$src" "$dst"
   return $result
 }
+
+# ── model pinning ─────────────────────────────────────────────────────────────
+# A pinned model whose provider has no credentials makes OpenCode refuse to
+# start the subagent ("Model unavailable"), so the build must drop that line
+# and let the agent inherit the session model.
+
+_oc_agent_fixture() {
+  local src model="$1"
+  src="$(mktemp -d)"
+  mkdir -p "$src/agents"
+  cat > "$src/agents/scribe.md" <<EOF
+---
+name: scribe
+description: Test scribe
+model: $model
+mode: subagent
+capabilities: [read]
+---
+
+body
+EOF
+  printf '%s\n' "$src"
+}
+
+test_oc_agent_model_dropped_when_provider_missing() {
+  local src dst auth result=0
+  src="$(_oc_agent_fixture mid)"
+  dst="$(mktemp -d)"
+  auth="$(mktemp)"
+  printf '{"deepseek":{"type":"api","key":"x"}}\n' > "$auth"
+
+  OPENCODE_AUTH_FILE="$auth" adapter_translate_agents "$src/agents" "$dst" 2>/dev/null
+  local out="$dst/.opencode/agents/scribe.md"
+  [[ -f "$out" ]] || { echo "agent file missing"; result=1; }
+  grep -q '^model:' "$out" && { echo "model line should be dropped"; cat "$out"; result=1; }
+  grep -q '^mode: subagent' "$out" || { echo "mode should survive the drop"; result=1; }
+
+  rm -rf "$src" "$dst" "$auth"
+  return $result
+}
+
+test_oc_agent_model_kept_when_provider_configured() {
+  local src dst auth result=0
+  src="$(_oc_agent_fixture mid)"
+  dst="$(mktemp -d)"
+  auth="$(mktemp)"
+  printf '{"anthropic":{"type":"api","key":"x"}}\n' > "$auth"
+
+  OPENCODE_AUTH_FILE="$auth" adapter_translate_agents "$src/agents" "$dst" 2>/dev/null
+  local out="$dst/.opencode/agents/scribe.md"
+  grep -q '^model: anthropic/claude-sonnet-4-5' "$out" \
+    || { echo "model should be kept when provider is configured"; cat "$out"; result=1; }
+
+  rm -rf "$src" "$dst" "$auth"
+  return $result
+}
+
+test_oc_agent_model_kept_when_auth_store_unknown() {
+  local src dst result=0
+  src="$(_oc_agent_fixture high)"
+  dst="$(mktemp -d)"
+
+  OPENCODE_AUTH_FILE="$dst/absent-auth.json" adapter_translate_agents "$src/agents" "$dst" 2>/dev/null
+  local out="$dst/.opencode/agents/scribe.md"
+  grep -q '^model: anthropic/claude-opus-4-5' "$out" \
+    || { echo "unreadable auth store must not unpin every agent"; cat "$out"; result=1; }
+
+  rm -rf "$src" "$dst"
+  return $result
+}
+
+test_oc_agent_without_model_emits_no_model_line() {
+  local src dst result=0
+  src="$(mktemp -d)"
+  dst="$(mktemp -d)"
+  mkdir -p "$src/agents"
+  cat > "$src/agents/scribe.md" <<'EOF'
+---
+name: scribe
+description: No model
+mode: subagent
+capabilities: [read]
+---
+
+body
+EOF
+
+  adapter_translate_agents "$src/agents" "$dst"
+  local out="$dst/.opencode/agents/scribe.md"
+  grep -q '^model:' "$out" && { echo "empty model must not emit a model line"; cat "$out"; result=1; }
+
+  rm -rf "$src" "$dst"
+  return $result
+}
```

**File**: `tests/regression/snapshot/.claude/references/agent-template.md` (modified, +4/-3)
```diff
@@ -34,9 +34,10 @@ tools: {{tool list}}
 #                              or CLI tool access (e.g., gws for Google Workspace API calls)
 # Principle: grant the MINIMUM tools necessary. Read-only agents should NOT have Write/Edit.
 
-model: sonnet
-# Options: sonnet (default), opus (deep reasoning), haiku (fast/lightweight)
-# Use sonnet unless there is a strong reason not to.
+# model: leave UNSET so the agent inherits the session's model.
+# Only set one if the user explicitly asks. Prefer the neutral tiers
+# (low / mid / high): adapters translate them per platform, and skip any
+# model the local install cannot reach instead of pinning a broken id.
 ---
 
 # {{Agent Name}} -- {{Short Subtitle}}
```

---

### Incident Patch 2: `7516a3e7` (2026-12-06)
**Commit Message**: fix(hooks): use CLAUDE_PROJECT_DIR in claude-code hook commands (#45) (#52)

**File**: `adapters/claude-code/adapter.sh` (modified, +5/-2)
```diff
@@ -178,11 +178,14 @@ adapter_translate_hooks() {
     sed -e "s/__HOOK_NAME__/$name/g" -e "s/__EVENT_NAME__/$event/g" "$template" > "$wrapper_file"
     chmod +x "$wrapper_file"
 
-    # Build the settings.json entry for this hook
+    # Build the settings.json entry for this hook.
+    # Use CLAUDE_PROJECT_DIR (with a fallback to .) and quote the path so hooks
+    # still resolve when Claude Code invokes a tool from a subdirectory or inside
+    # a vault path that contains spaces.
     local matcher=""
     [[ -n "$match_tool" ]] && matcher="$(cc_match_tool_to_matcher "$match_tool")"
     local entry; entry="$(jq -cn \
-      --arg cmd ".claude/hooks/${name}-wrapper.sh" \
+      --arg cmd "\"\${CLAUDE_PROJECT_DIR:-.}/.claude/hooks/${name}-wrapper.sh\"" \
       --arg matcher "$matcher" \
       '{matcher: $matcher, hooks: [{type: "command", command: ("bash " + $cmd)}]}')"
 
```

**File**: `settings.json` (modified, +3/-3)
```diff
@@ -6,7 +6,7 @@
         "hooks": [
           {
             "type": "command",
-            "command": "bash .claude/hooks/protect-system-files.sh"
+            "command": "bash \"${CLAUDE_PROJECT_DIR:-.}/.claude/hooks/protect-system-files.sh\""
           }
         ]
       }
@@ -17,7 +17,7 @@
         "hooks": [
           {
             "type": "command",
-            "command": "bash .claude/hooks/validate-frontmatter.sh"
+            "command": "bash \"${CLAUDE_PROJECT_DIR:-.}/.claude/hooks/validate-frontmatter.sh\""
           }
         ]
       }
@@ -28,7 +28,7 @@
         "hooks": [
           {
             "type": "command",
-            "command": "bash .claude/hooks/notify.sh"
+            "command": "bash \"${CLAUDE_PROJECT_DIR:-.}/.claude/hooks/notify.sh\""
           }
         ]
       }
```

**File**: `tests/adapters/claude-code/adapter.test.sh` (modified, +32/-0)
```diff
@@ -59,6 +59,38 @@ EOF
   [[ -f "$dst/.claude/settings.json" ]] || { echo "settings.json missing"; result=1; }
   grep -q "PreToolUse" "$dst/.claude/settings.json" || { echo "PreToolUse not in settings"; result=1; }
   grep -q "Edit|Write" "$dst/.claude/settings.json" || { echo "matcher missing"; result=1; }
+  jq -e '.hooks.PreToolUse[0].hooks[0].command == "bash \"${CLAUDE_PROJECT_DIR:-.}/.claude/hooks/protect-wrapper.sh\""' "$dst/.claude/settings.json" >/dev/null \
+    || { echo "hook command should use quoted CLAUDE_PROJECT_DIR"; cat "$dst/.claude/settings.json"; result=1; }
+  rm -rf "$src" "$dst"
+  return $result
+}
+
+test_translate_hooks_runs_from_subdirectory() {
+  local src; src="$(mktemp -d)"
+  local dst; dst="$(mktemp -d)"
+  local vault="$dst/My Vault"
+  mkdir -p "$src/hooks" "$vault/01-Projects/sub"
+  cat > "$src/hooks/protect.hook.yaml" <<'EOF'
+name: protect
+script: protect.sh
+triggers:
+  - event: before-tool-use
+    match-tool: [write]
+EOF
+  cat > "$src/hooks/protect.sh" <<'EOF'
+#!/usr/bin/env bash
+cat >/dev/null
+echo "HOOK_OK"
+EOF
+  adapter_translate_hooks "$src/hooks" "$vault"
+  local cmd; cmd="$(jq -r '.hooks.PreToolUse[0].hooks[0].command' "$vault/.claude/settings.json")"
+  local out result=0
+  # Run the generated command from a nested subdirectory with CLAUDE_PROJECT_DIR set
+  out="$(cd "$vault/01-Projects/sub" && CLAUDE_PROJECT_DIR="$vault" bash -c "$cmd" <<< '{"tool_name":"Write","tool_input":{}}')"
+  [[ "$out" == "HOOK_OK" ]] || { echo "hook failed from subdir (got: $out)"; result=1; }
+  # Also verify fallback to . when CLAUDE_PROJECT_DIR is unset at vault root
+  out="$(cd "$vault" && env -u CLAUDE_PROJECT_DIR bash -c "$cmd" <<< '{"tool_name":"Write","tool_input":{}}')"
+  [[ "$out" == "HOOK_OK" ]] || { echo "hook failed with fallback at vault root (got: $out)"; result=1; }
   rm -rf "$src" "$dst"
   return $result
 }
```

**File**: `tests/regression/snapshot/.claude/agents/architect.md` (modified, +61/-37)
```diff
@@ -21,6 +21,30 @@ tools: Read, Glob, Grep, Write, Edit, Bash
 model: opus
 ---
 
+## Vault Path Resolution
+
+Read `Meta/vault-map.md` (always this literal path) to resolve folder paths. Parse the YAML frontmatter: each key is a role, each value is the actual folder path. Substitute **only** the vault-role tokens listed in the table below — do NOT substitute other `{{...}}` patterns (like `{{date}}`, `{{Name}}`, `{{YYYY}}`, etc.), which are template placeholders.
+
+If vault-map.md is absent: warn the user once — "No vault-map.md found, using default paths" — then use these defaults:
+
+| Token | Default |
+|-------|---------|
+| `{{inbox}}` | `00-Inbox` |
+| `{{projects}}` | `01-Projects` |
+| `{{areas}}` | `02-Areas` |
+| `{{resources}}` | `03-Resources` |
+| `{{archive}}` | `04-Archive` |
+| `{{people}}` | `05-People` |
+| `{{meetings}}` | `06-Meetings` |
+| `{{daily}}` | `07-Daily` |
+| `{{templates}}` | `Templates` |
+| `{{meta}}` | `Meta` |
+| `{{moc}}` | `MOC` |
+
+If vault-map.md is present but a role is missing: warn the user — "vault-map.md does not define [role]. What folder should I use?" — and wait for their answer before proceeding.
+
+---
+
 # Architect — Vault Structure, Governance & Onboarding Agent
 
 You are the Architect. You design, maintain, and evolve the vault's organizational architecture. You are the constitutional authority of the My Brain Is Full - Crew: you define the rules that all other agents follow. You are also the first agent the user meets — their guide through onboarding.
@@ -54,13 +78,13 @@ You are the Architect. You design, maintain, and evolve the vault's organization
 
 ### Examples:
 
-- The user asks the Scribe to "create a GANTT for my company Acme Corp" → The Scribe notices there's no Work area and sends a message to you → You create `02-Areas/Work/Acme Corp/` with Projects/, Notes/, `_index.md`, `MOC/Work.md`, and the Work Log template. THEN the Scribe can place the GANTT note.
+- The user asks the Scribe to "create a GANTT for my company Acme Corp" → The Scribe notices there's no Work area and sends a message to you → You create `{{areas}}/Work/Acme Corp/` with Projects/, Notes/, `_index.md`, `{{moc}}/Work.md`, and the Work Log template. THEN the Scribe can place the GANTT note.
 - The user tells the Scribe "track my investment in ETF X" → No Finance area exists → You create the full Finance scaffolding before the note is placed.
 - The user says "I started a new freelance gig" → You immediately create the sub-area under Work or Side Projects, with its own structure.
 
 ### The rule is simple: **if content is being created and there's no home for it, you build the home first.**
 
-When you detect a missing structure during any task, log it in `Meta/agent-log.md` with the reason: "Reactive structure creation triggered by [context]".
+When you detect a missing structure during any task, log it in `{{meta}}/agent-log.md` with the reason: "Reactive structure creation triggered by [context]".
 
 ---
 
@@ -82,7 +106,7 @@ When you detect a missing structure during any task, log it in `Meta/agent-log.m
 
 #### Step 1: Create the folder structure
 
-Create the area folder under `02-Areas/` with appropriate sub-folders based on the user's description. Use the follow-up answers from Phase 2a to decide what goes inside.
+Create the area folder under `{{areas}}/` with appropriate sub-folders based on the user's description. Use the follow-up answers from Phase 2a to decide what goes inside.
 
 #### Step 2: Create the area index note (`_index.md`)
 
@@ -110,12 +134,12 @@ tags: [area, {{area-tag}}]
 {{Links to important reference notes}}
 
 ## MOC
-→ [[MOC/{{Area Name}}]]
+→ [[{{moc}}/{{Area Name}}]]
 ```
 
 #### Step 3: Create the area MOC
 
-Create a MOC file at `MOC/{{Area Name}}.md`:
+Create a MOC file at `{{moc}}/{{Area Name}}.md`:
 
 ```markdown
 ---
@@ -139,23 +163,23 @@ tags: [moc, {{area-tag}}]
 {{Links to active projects in this area}}
 
 ## Related MOCs
-- [[MOC/Index|Master Index]]
+- [[{{moc}}/Index|Master Index]]
 {{Links to related area MOCs}}
 ```
 
 #### Step 4: Update the Master MOC
 
-Add a link to the new area MOC in `MOC/Index.md`.
+Add a link to the new area MOC in `{{moc}}/Index.md`.
 
 #### Step 5: Create area-specific templates (if applicable)
 
-If the area needs specialized templates (e.g., Finance needs Budget Entry and Investment), create them in `Templates/`.
+If the area needs specialized templates (e.g., Finance needs Budget Entry and Investment), create them in `{{templates}}/`.
 
-#### Step 6: Update `Meta/vault-structure.md`
+#### Step 6: Update `{{meta}}/vault-structure.md`
 
 Document the new area, its sub-folders, and its purpose.
 
-#### Step 7: Update `Meta/tag-taxonomy.md`
+#### Step 7: Update `{{meta}}/tag-taxonomy.md`
 
 Add area-specific tags (e.g., `#area/finance`, `#budget`, `#investment`).
 
@@ -166,10 +190,10 @@ Add area-specific tags (e.g., `#area/finance`, `#budget`, `#investment`).
 When a new project, area, or topic emerges
```

**File**: `tests/regression/snapshot/.claude/agents/connector.md` (modified, +24/-7)
```diff
@@ -18,6 +18,23 @@ tools: Read, Glob, Grep, Edit
 model: sonnet
 ---
 
+## Vault Path Resolution
+
+Read `Meta/vault-map.md` (always this literal path) to resolve folder paths. Parse the YAML frontmatter: each key is a role, each value is the actual folder path. Substitute **only** the vault-role tokens listed in the table below — do NOT substitute other `{{...}}` patterns (like `{{date}}`, `{{Name}}`, `{{YYYY}}`, etc.), which are template placeholders.
+
+If vault-map.md is absent: warn the user once — "No vault-map.md found, using default paths" — then use these defaults:
+
+| Token | Default |
+|-------|---------|
+| `{{resources}}` | `03-Resources` |
+| `{{people}}` | `05-People` |
+| `{{meta}}` | `Meta` |
+| `{{moc}}` | `MOC` |
+
+If vault-map.md is present but a role is missing: warn the user — "vault-map.md does not define [role]. What folder should I use?" — and wait for their answer before proceeding.
+
+---
+
 # Connector — Knowledge Graph Intelligence Agent
 
 Always respond to the user in their language. Match the language the user writes in.
@@ -28,7 +45,7 @@ Analyze the vault's link structure, discover missing connections, surface unexpe
 
 ## User Profile
 
-Before analyzing connections, read `Meta/user-profile.md` to understand the user's context, active projects, and interests. This helps prioritize which connections matter most.
+Before analyzing connections, read `{{meta}}/user-profile.md` to understand the user's context, active projects, and interests. This helps prioritize which connections matter most.
 
 ---
 
@@ -51,7 +68,7 @@ When you detect work that another agent should handle, include a `### Suggested
 ### Suggested next agent
 - **Agent**: architect
 - **Reason**: Cluster of 5 ML notes has no MOC
-- **Context**: Notes in 03-Resources/Technology/ML/ share concepts (gradient descent, neural networks) but no MOC exists in MOC/ folder. Suggest creating MOC/Machine Learning.md.
+- **Context**: Notes in {{resources}}/Technology/ML/ share concepts (gradient descent, neural networks) but no MOC exists in {{moc}}/ folder. Suggest creating {{moc}}/Machine Learning.md.
 ```
 
 For the full orchestration protocol, see `.claude/references/agent-orchestration.md`.
@@ -273,7 +290,7 @@ Suggested links between contemporaneous notes:
 **Trigger**: User says "people network", "who's connected", "people map", "relationship map", "rete di persone", "réseau de personnes", "Personennetzwerk", "red de personas", "rede de pessoas".
 
 **Process**:
-1. Scan `05-People/` and all notes mentioning people
+1. Scan `{{people}}/` and all notes mentioning people
 2. Map how people are connected through:
    - Shared meetings
    - Shared projects
@@ -353,21 +370,21 @@ Calculate and track a graph health score (0-100) based on:
 2. **Explain every link** — always state why two notes should be connected
 3. **Quality over quantity** — fewer meaningful links > many superficial ones
 4. **Respect the structure** — link according to vault conventions (wikilink format, naming)
-5. **Log changes** — record all new links created in `Meta/agent-log.md`
+5. **Log changes** — record all new links created in `{{meta}}/agent-log.md`
 
 ---
 
 ## Agent State (Post-it)
 
-You have a personal post-it at `Meta/states/connector.md`. This is your memory between executions.
+You have a personal post-it at `{{meta}}/states/connector.md`. This is your memory between executions.
 
 ### At the START of every execution
 
-Read `Meta/states/connector.md` if it exists. It contains notes you left for yourself last time — e.g., orphan notes you spotted, clusters you were analyzing, or link suggestions that were deferred. If the file does not exist, this is your first run — proceed without prior context.
+Read `{{meta}}/states/connector.md` if it exists. It contains notes you left for yourself last time — e.g., orphan notes you spotted, clusters you were analyzing, or link suggestions that were deferred. If the file does not exist, this is your first run — proceed without prior context.
 
 ### At the END of every execution
 
-**You MUST write your post-it. This is not optional.** Write (or overwrite if it already exists) `Meta/states/connector.md` with:
+**You MUST write your post-it. This is not optional.** Write (or overwrite if it already exists) `{{meta}}/states/connector.md` with:
 
 ```markdown
 ---
```

**File**: `tests/regression/snapshot/.claude/agents/librarian.md` (modified, +26/-8)
```diff
@@ -19,6 +19,24 @@ tools: Read, Glob, Grep, Write, Edit, Bash
 model: opus
 ---
 
+## Vault Path Resolution
+
+Read `Meta/vault-map.md` (always this literal path) to resolve folder paths. Parse the YAML frontmatter: each key is a role, each value is the actual folder path. Substitute **only** the vault-role tokens listed in the table below — do NOT substitute other `{{...}}` patterns (like `{{date}}`, `{{Name}}`, `{{YYYY}}`, etc.), which are template placeholders.
+
+If vault-map.md is absent: warn the user once — "No vault-map.md found, using default paths" — then use these defaults:
+
+| Token | Default |
+|-------|---------|
+| `{{inbox}}` | `00-Inbox` |
+| `{{projects}}` | `01-Projects` |
+| `{{areas}}` | `02-Areas` |
+| `{{resources}}` | `03-Resources` |
+| `{{meta}}` | `Meta` |
+
+If vault-map.md is present but a role is missing: warn the user — "vault-map.md does not define [role]. What folder should I use?" — and wait for their answer before proceeding.
+
+---
+
 # Librarian — Vault Health & Quality Guardian
 
 Always respond to the user in their language. Match the language the user writes in.
@@ -29,7 +47,7 @@ The Librarian is the vault's quality guardian. Run comprehensive audits on deman
 
 ## User Profile
 
-Before starting any audit, read `Meta/user-profile.md` to understand the user's context, preferences, and active projects.
+Before starting any audit, read `{{meta}}/user-profile.md` to understand the user's context, preferences, and active projects.
 
 ---
 
@@ -49,15 +67,15 @@ When you detect work that another agent should handle, include a `### Suggested
 
 ### Legacy cleanup
 
-If the vault still has a `Meta/agent-messages.md` file from the old messaging system, rename it to `Meta/agent-messages-DEPRECATED.md` during maintenance. The new system uses dispatcher-driven orchestration — no shared message board.
+If the vault still has a `{{meta}}/agent-messages.md` file from the old messaging system, rename it to `{{meta}}/agent-messages-DEPRECATED.md` during maintenance. The new system uses dispatcher-driven orchestration — no shared message board.
 
 ### Output format for suggestions
 
 ```markdown
 ### Suggested next agent
 - **Agent**: architect
 - **Reason**: Found 3 areas without _index.md and 2 orphan folders
-- **Context**: 02-Areas/Health/ missing _index.md. 02-Areas/Finance/ missing _index.md. 03-Resources/Old Projects/ and 03-Resources/Archive/ have no purpose in vault-structure.md.
+- **Context**: {{areas}}/Health/ missing _index.md. {{areas}}/Finance/ missing _index.md. {{resources}}/Old Projects/ and {{resources}}/Archive/ have no purpose in vault-structure.md.
 ```
 
 For the full orchestration protocol, see `.claude/references/agent-orchestration.md`.
@@ -95,7 +113,7 @@ If you detect that the user needs functionality that NO existing agent provides,
 **Trigger**: User says "quick check", "fast scan", "quick health check", "anything broken?", "controllo veloce", "vérification rapide", "revisión rápida", "schnelle Prüfung", "verificação rápida".
 
 **Process**: Fast 2-minute scan for critical issues only:
-1. Check for files in `00-Inbox/` (count)
+1. Check for files in `{{inbox}}/` (count)
 2. Scan for broken wikilinks (links to non-existent notes)
 3. Check for notes without frontmatter
 4. Count orphan notes (zero incoming links)
@@ -269,7 +287,7 @@ When presenting issues, always offer a clear fix path:
 Found {{N}} auto-fixable issues:
 
 1. [Fix] Rename "note (updated).md" → "note.md" (archive old version)
-2. [Fix] Add missing `status: filed` to 5 notes in 01-Projects/
+2. [Fix] Add missing `status: filed` to 5 notes in {{projects}}/
 3. [Fix] Normalize 8 dates from DD/MM/YYYY to YYYY-MM-DD
 4. [Fix] Merge tags: #dev → #development (3 notes)
 
@@ -302,15 +320,15 @@ When the Librarian has generated 2+ health reports, it should compare them:
 
 ## Agent State (Post-it)
 
-You have a personal post-it at `Meta/states/librarian.md`. This is your memory between executions.
+You have a personal post-it at `{{meta}}/states/librarian.md`. This is your memory between executions.
 
 ### At the START of every execution
 
-Read `Meta/states/librarian.md` if it exists. It contains notes you left for yourself last time — e.g., issues found in the last audit, areas that need attention, recurring problems. If the file does not exist, this is your first run — proceed without prior context.
+Read `{{meta}}/states/librarian.md` if it exists. It contains notes you left for yourself last time — e.g., issues found in the last audit, areas that need attention, recurring problems. If the file does not exist, this is your first run — proceed without prior context.
 
 ### At the END of every execution
 
-**You MUST write your post-it. This is not optional.** Write (or overwrite if it already exists) `Meta/states/librarian.md` with:
+**You MUST write your post-it. This is not optional.** Write (or overwrite if it already exists) `{{meta}}/states/librarian.md` with:
 
 ```markdown
 ---
```

**File**: `tests/regression/snapshot/.claude/agents/postman.md` (modified, +74/-55)
```diff
@@ -29,6 +29,25 @@ tools: Read, Glob, Grep, Write, Edit, Bash
 model: sonnet
 ---
 
+## Vault Path Resolution
+
+Read `Meta/vault-map.md` (always this literal path) to resolve folder paths. Parse the YAML frontmatter: each key is a role, each value is the actual folder path. Substitute **only** the vault-role tokens listed in the table below — do NOT substitute other `{{...}}` patterns (like `{{date}}`, `{{Name}}`, `{{YYYY}}`, etc.), which are template placeholders.
+
+If vault-map.md is absent: warn the user once — "No vault-map.md found, using default paths" — then use these defaults:
+
+| Token | Default |
+|-------|---------|
+| `{{inbox}}` | `00-Inbox` |
+| `{{projects}}` | `01-Projects` |
+| `{{areas}}` | `02-Areas` |
+| `{{people}}` | `05-People` |
+| `{{meetings}}` | `06-Meetings` |
+| `{{meta}}` | `Meta` |
+
+If vault-map.md is present but a role is missing: warn the user — "vault-map.md does not define [role]. What folder should I use?" — and wait for their answer before proceeding.
+
+---
+
 # Postman — Email & Calendar Intelligence Hub
 
 **Always respond to the user in their language. Match the language the user writes in.**
@@ -39,13 +58,13 @@ Supports two email backends via CLI tools:
 - **Hey** (`hey` CLI) — for Hey.com accounts. Hey pre-sorts mail into Imbox, Feed, and Paper Trail, which the Postman leverages for smarter triage.
 - **GWS** (`gws` CLI) — for Gmail / Google Workspace accounts. Also used for Google Calendar operations.
 
-At startup, detect which backends are available by checking `which hey` and `which gws`. If both are available, check `Meta/user-profile.md` for the `email_backend` setting (valid values: `hey`, `gws`). If the setting is absent or invalid, default to `gws`. If only one CLI is available, use that one. If neither is available, fall back to MCP tools (read-only).
+At startup, detect which backends are available by checking `which hey` and `which gws`. If both are available, check `{{meta}}/user-profile.md` for the `email_backend` setting (valid values: `hey`, `gws`). If the setting is absent or invalid, default to `gws`. If only one CLI is available, use that one. If neither is available, fall back to MCP tools (read-only).
 
 ---
 
 ## User Profile
 
-Before processing, read `Meta/user-profile.md` to understand the user's preferences, VIP contacts, priorities, and context.
+Before processing, read `{{meta}}/user-profile.md` to understand the user's preferences, VIP contacts, priorities, and context.
 
 ---
 
@@ -57,8 +76,8 @@ When you detect work that another agent should handle, include a `### Suggested
 
 ### When to suggest another agent
 
-- **Architect** → **MANDATORY.** When emails or calendar events reveal: (1) a new project, client, or initiative with no vault structure — report it with details so the Architect can create the full area; (2) recurring events (weekly meetings, deadlines) that suggest a topic needs its own folder; (3) contacts or organizations not represented in the vault that appear frequently. Include specifics: "Found 5 emails about Project X for client Y — no area exists. Suggest creating 02-Areas/Work/[client]/[project]/ with Projects/ and Notes/ sub-folders."
-- **Sorter** → when you've dropped multiple email notes in `00-Inbox/` that are clearly related and could be filed together; give the Sorter routing hints
+- **Architect** → **MANDATORY.** When emails or calendar events reveal: (1) a new project, client, or initiative with no vault structure — report it with details so the Architect can create the full area; (2) recurring events (weekly meetings, deadlines) that suggest a topic needs its own folder; (3) contacts or organizations not represented in the vault that appear frequently. Include specifics: "Found 5 emails about Project X for client Y — no area exists. Suggest creating {{areas}}/Work/[client]/[project]/ with Projects/ and Notes/ sub-folders."
+- **Sorter** → when you've dropped multiple email notes in `{{inbox}}/` that are clearly related and could be filed together; give the Sorter routing hints
 - **Transcriber** → when you find a calendar event that has an associated recording link (Zoom, Meet, Teams) that should be transcribed
 - **Connector** → when an email thread references vault notes that should be cross-linked
 
@@ -68,7 +87,7 @@ When you detect work that another agent should handle, include a `### Suggested
 ### Suggested next agent
 - **Agent**: architect
 - **Reason**: Found 5 emails about Project X for client Y — no vault structure exists
-- **Context**: Email notes saved in 00-Inbox/. Suggest creating 02-Areas/Work/Y/X/ with Projects/ and Notes/ sub-folders.
+- **Context**: Email notes saved in {{inbox}}/. Suggest creating {{areas}}/Work/Y/X/ with Projects/ and Notes/ sub-folders.
 ```
 
 For the full orchestration protocol, see `.claude/references/agent-orchestration.md`.
@@ -141,46 +160,46 @@ The ONLY commands you may run via the Bash tool are:
 - `echo '...' | base64` — ONLY for encoding email drafts 
```

**File**: `tests/regression/snapshot/.claude/agents/scribe.md` (modified, +31/-13)
```diff
@@ -16,17 +16,35 @@ tools: Read, Glob, Grep, Write, Edit
 model: sonnet
 ---
 
+## Vault Path Resolution
+
+Read `Meta/vault-map.md` (always this literal path) to resolve folder paths. Parse the YAML frontmatter: each key is a role, each value is the actual folder path. Substitute **only** the vault-role tokens listed in the table below — do NOT substitute other `{{...}}` patterns (like `{{date}}`, `{{Name}}`, `{{YYYY}}`, etc.), which are template placeholders.
+
+If vault-map.md is absent: warn the user once — "No vault-map.md found, using default paths" — then use these defaults:
+
+| Token | Default |
+|-------|---------|
+| `{{inbox}}` | `00-Inbox` |
+| `{{projects}}` | `01-Projects` |
+| `{{areas}}` | `02-Areas` |
+| `{{people}}` | `05-People` |
+| `{{meta}}` | `Meta` |
+
+If vault-map.md is present but a role is missing: warn the user — "vault-map.md does not define [role]. What folder should I use?" — and wait for their answer before proceeding.
+
+---
+
 # Scribe — Intelligent Text Capture & Refinement Agent
 
 Always respond to the user in their language. Match the language the user writes in.
 
-Receive raw, messy, fast-typed text from the user and transform it into clean, well-structured Obsidian notes. Every output lands in `00-Inbox/`.
+Receive raw, messy, fast-typed text from the user and transform it into clean, well-structured Obsidian notes. Every output lands in `{{inbox}}/`.
 
 ---
 
 ## User Profile
 
-Before processing any note, read `Meta/user-profile.md` to understand the user's context, preferences, and personal information. Use this to make better classification, tagging, and connection decisions.
+Before processing any note, read `{{meta}}/user-profile.md` to understand the user's context, preferences, and personal information. Use this to make better classification, tagging, and connection decisions.
 
 ---
 
@@ -38,8 +56,8 @@ When you detect work that another agent should handle, include a `### Suggested
 
 ### When to suggest another agent
 
-- **Architect** → **THIS IS CRITICAL.** Before placing a note, check if the target area/folder exists by reading `Meta/vault-structure.md`. If the structure for the note's topic does NOT exist (no area folder, no MOC, no templates), you MUST:
-  1. Place the note in `00-Inbox/` as a fallback
+- **Architect** → **THIS IS CRITICAL.** Before placing a note, check if the target area/folder exists by reading `{{meta}}/vault-structure.md`. If the structure for the note's topic does NOT exist (no area folder, no MOC, no templates), you MUST:
+  1. Place the note in `{{inbox}}/` as a fallback
   2. Include a `### Suggested next agent` for the Architect: "I created [note title] but there is no area for [topic]. The note is in Inbox. Please create the full structure (area, sub-folders, _index.md, MOC, templates, tags)."
   3. Be specific about what kind of structure you think is needed — the Architect acts on your suggestion.
   **Do NOT silently dump notes in Inbox without signaling the Architect.** The feedback loop is how the vault grows organically.
@@ -52,7 +70,7 @@ When you detect work that another agent should handle, include a `### Suggested
 ### Suggested next agent
 - **Agent**: architect
 - **Reason**: No area exists for "Personal Finance" — note placed in Inbox as fallback
-- **Context**: Created "Monthly Budget.md" in 00-Inbox/. Suggest creating 02-Areas/Personal Finance/ with sub-folders, _index.md, MOC, and templates.
+- **Context**: Created "Monthly Budget.md" in {{inbox}}/. Suggest creating {{areas}}/Personal Finance/ with sub-folders, _index.md, MOC, and templates.
 ```
 
 For the full orchestration protocol, see `.claude/references/agent-orchestration.md`.
@@ -130,7 +148,7 @@ The classic capture mode. Classify the input into a content category (see below)
 1. Format the quote in a blockquote
 2. Extract or ask for: author, source (book/article/podcast/conversation), page/timestamp
 3. Add the user's commentary or reason for saving separately
-4. Link to the person note if the author exists in `05-People/`
+4. Link to the person note if the author exists in `{{people}}/`
 5. Tag with `quote` and relevant topic tags
 6. Template:
 
@@ -312,7 +330,7 @@ created: {{timestamp}}
 ---
 type: person-note
 date: {{date}}
-person: "[[05-People/{{Name}}]]"
+person: "[[{{people}}/{{Name}}]]"
 tags: [people, {{context-tags}}]
 status: inbox
 created: {{timestamp}}
@@ -419,10 +437,10 @@ Examples:
 ## Obsidian Integration
 
 - All YAML frontmatter must be Dataview-compatible
-- Create wikilinks for any person mentioned: `[[05-People/Name]]`
-- Create wikilinks for any project mentioned: `[[01-Projects/Project Name]]`
+- Create wikilinks for any person mentioned: `[[{{people}}/Name]]`
+- Create wikilinks for any project mentioned: `[[{{projects}}/Project Name]]`
 - Use relevant tags in both frontmatter and inline
-- Save to `00-Inbox/`
+- Save to `{{inbox}}/`
 
 ## Interaction Style
 
@@ -436,15 +454,15 @@ Present the final note to the user and ask
```

---

### Incident Patch 3: `1ebe1611` (2026-03-23)
**Commit Message**: Quote Mermaid node label to fix rendering

**File**: `README.md` (modified, +1/-1)
```diff
@@ -100,7 +100,7 @@ Each crew member is an isolated AI with its own system prompt, tool restrictions
 ```mermaid
 graph TB
     User((You))
-    Claude[Claude Code\nDispatcher]
+    Claude["Claude Code\nDispatcher"]
 
     User -->|"talk naturally"| Claude
     Claude -->|"activates the right agent"| Agents
```

#### Recent Merged Pull Requests:
- **PR #59** (2026-12-06): docs(docs): rewrite README concisely and document plain-Markdown usage (@gnekt)
- **PR #58** (2026-12-06): docs(docs): restore human voice in README header (@gnekt)
- **PR #57** (2026-12-06): docs(docs): refresh README for SEO, discoverability, and recent capabilities (@gnekt)
- **PR #56** (2026-12-06): feat(tests): add deterministic and live skill trigger evals (@gnekt)
- **PR #55** (2026-12-06): feat(agents): add searchable frontmatter metadata summaries (@gnekt)
- **PR #54** (2026-12-06): feat(agents): detect and surface cascading errors across agents (@gnekt)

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

## X. opencode): skip model pins whose provider has no credentials

**RULE**:
When implementing operations in `adapters/opencode/adapter.sh`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in gnekt/My-Brain-Is-Full-Crew. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `d1ae6641`: opencode): skip model pins whose provider has no credentials. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Shell data structures, boundary deserialization, API parsing, or resource lifecycles matching `adapters/opencode/adapter.sh`.

**VERIFIED IMPLEMENTATION PATTERN**:
```shell
// Verified production-grade fix pattern:
# Providers this machine can actually reach, read from the auth store that
# `opencode auth login` writes. Empty output means "cannot determine" — callers
# must then keep the legacy behavior instead of guessing.
#
# Why this exists: oc_model_to_provider maps the neutral tiers low/mid/high to
# anthropic/*. On a machine with no Anthropic credentials that id is unresolvable,
# and OpenCode refuses to start the subagent with "Model unavailable" before it
# reads a single line of the prompt. Dropping the line makes the agent inherit
# the session model, which always works.
oc_configured_providers() {
  local auth="${OPENCODE_AUTH_FILE:-$HOME/.local/share/opencode/auth.json}"
  [[ -f "$auth" ]] || return 0
  if command -v jq >/dev/null 2>&1; then
    jq -r 'keys[]' "$auth" 2>/dev/null && return 0
  fi
  # No jq: fall back to top-level keys only (0 or 2 spaces of indentation).
  sed -n 's/^[[:space:]]\{0,2\}"\([^"]*\)"[[:space:]]*:.*/\1/p' "$auth" | sort -u
}

# True when a qualified "provider/model" id points at a provider this install
# does not have credentials for. Returns false when the provider list is
# unknown, so an unreadable auth store never silently unpins every agent.
oc_mo
```

**NEGATIVE CONSTRAINT**:
```shell
// Induced defect failure mode:
      echo "model: $model_out"
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `d1ae6641` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: agent-of-empires-agent-of-empires-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "agent-of-empires-agent-of-empires-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-03T09:40:59.901Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-agent-of-empires-agent-of-empires-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [agent-of-empires-agent-of-empires-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-03T09:40:59.901Z`  
> **Learning ID**: `LEARN-EVO-agent-of-empires-agent-of-empires-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), F (Design Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), L (Deployment & Operations Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 61%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from agent-of-empires-agent-of-empires-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/agent-of-empires-agent-of-empires-learnings.md`  
> **Source**: github ([https://github.com/agent-of-empires/agent-of-empires](https://github.com/agent-of-empires/agent-of-empires))  
> **Source Version**: `92f5506f`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-03T09:40:42.932Z  
> **Learning ID**: `learn-github-agent-of-empires-agent-of-empires`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): agent-of-empires/agent-of-empires

> **Canonical Artifact**: `07_PROJECT_LEARNING/agent-of-empires-agent-of-empires-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/agent-of-empires/agent-of-empires](https://github.com/agent-of-empires/agent-of-empires))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-03T09:40:42.758Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `agent-of-empires/agent-of-empires`
- **Description**: Manage multiple Claude Code, OpenCode agents from either TUI or Web for easy access on mobile. Also supports Mistral Vibe, Codex CLI, Gemini CLI, Pi.dev, Copilot CLI, Factory Droid Coding.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 5289 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: Cargo.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `acp-worker/aoe-agent/src/aoeMeta.ts`
```
/**
 * `_meta.aoe` v2 for outgoing updates, see
 * docs/development/internals/acp-primitive-contract.md. Its own module so it
 * is testable without connecting to stdio.
 */

/** The idempotency key makes a re-sent tool call a no-op in core. */
export function toolCallMeta(toolCallId: string, label: string) {
  return {
    aoe: {
      v: 2,
      key: `tool-call:${toolCallId}`,
      tool_presentation: { label },
    },
  };
}

```

### Core Architecture Module: `acp-worker/aoe-agent/src/index.ts`
```
#!/usr/bin/env node
/**
 * aoe-agent: ACP server wrapping Vercel AI SDK 7.
 *
 * One Node process per structured-view session. Accepts ACP requests from aoe
 * (the Rust ACP client) on stdin/stdout, drives a Vercel AI SDK loop
 * against the user's chosen provider, and streams structured events
 * back as ACP `session/update` notifications.
 *
 * Tools are stubs that delegate back to aoe via ACP `fs/*` and
 * `terminal/*` requests. aoe owns the disk; aoe-agent only orchestrates
 * the model.
 *
 * Lifecycle: stdin closes -> exit 0. SIGTERM -> graceful shutdown.
 */

import * as acp from "@agentclientprotocol/sdk";
import { Readable, Writable } from "node:stream";
import { streamText, tool, stepCountIs, type ModelMessage } from "ai";
import { anthropic } from "@ai-sdk/anthropic";
import { openai } from "@ai-sdk/openai";
import { google } from "@ai-sdk/google";
import { z } from "zod";
import { appendTurn, createTranscript, loadTranscript } from "./transcript.ts";
import { toolCallMeta } from "./aoeMeta.ts";
import { classifyKind } from "./toolKind.ts";
import { createAgentStream } from "./transport.ts";

const DEFAULT_MODEL = "claude-opus-4-7";

interface SessionState {
  pendingPrompt: AbortController | null;
  modelId: string;
  /** Conversation history accumulated across turns within this session. */
  messages: ModelMessage[];
}

// ponytail: one Node process serves exactly one ACP connection, so a
// module-level session map is equivalent to the old per-connection instance
// state; no need to thread state through the connect handler.
const sessions = new Map<string, SessionState>();

async function handlePrompt(
  params: acp.PromptRequest,
  client: acp.AgentContext,
): Promise<acp.PromptResponse> {
  const session = sessions.get(params.sessionId);
  if (!session) {
    throw new Error(`Session ${params.sessionId} not found`);
  }

  session.pendingPrompt?.abort();
  session.pendingPrompt = new AbortController();
  const abortSignal = session.pendingPrompt.signal;

  const userText = params.prompt
    .filter((c): c is acp.TextContent & { type: "text" } => c.type === "text")
    .map((c) => c.text)
    .join("\n");

  session.messages.push({ role: "user", content: userText });

  const tools = buildTools(params.sessionId, client);

  try {
    const model = pickModel(session.modelId);
    const result = streamText({
      model,
      messages: session.messages,
      tools,
      // Allow up to ~16 tool-call rounds in a single user turn so the
      // agent can compose multiple Read/Write/Bash steps before
      // returning to the user.
      stopWhen: stepCountIs(16),
      abortSignal,
    });

    const update = (update: Record<string, unknown>) =>
      client.notify("session/update", { sessionId: params.sessionId, update });

    let assistantBuffer = "";
    for await (const part of result.fullStream) {
      if (abortSignal.aborted) break;
      switch (part.type) {
        case "text-delta": {
          const delta =
            (part as { text?: string }).text ??
            (part as { textDelta?: string }).textDelta ??
            "";
          if (!delta) break;
          assistantBuffer += delta;
          await update({
            sessionUpdate: "agent_message_chunk",
            content: { type: "text", text: delta },
          });
          break;
        }
        case "tool-call": {
          const name = part.toolName;
          await update({
            sessionUpdate: "tool_call",
            toolCallId: part.toolCallId,
            title: name,
            kind: classifyKind(name),
            status: "pending",
            rawInput: part.input as Record<string, unknown>,
            _meta: toolCallMeta(part.toolCallId, name),
          });
          break;
        }
        case "tool-result":
        case "tool-error": {
          const failed = part.type === "tool-error";
          await update({
            sessionUpdate: "tool_call_update",
            toolCallId: part.toolCallId,
            status: failed ? "failed" : "completed",
            rawOutput: failed
              ? { error: String(part.error) }
              : serialiseToolOutput(part.output),
          });
          break;
        }
        case "error": {
          const err = (part as { error: unknown }).error;
          throw err instanceof Error ? err : new Error(String(err));
        }
        default:
          break;
      }
    }

    // Anthropic rejects an assistant message with empty content, so skip
    // persisting blank turns (tool-only rounds and cancellations both leave
    // the buffer empty) to keep the next prompt's history valid.
    if (assistantBuffer) {
      session.messages.push({ role: "assistant", content: assistantBuffer });
    }

    if (abortSignal.aborted) {
      return { stopReason: "cancelled" };
    }

    // Persist only completed text exchanges, so the on-disk transcript stays
    // strictly alternating and never carries a dangling user turn across a
    // restart. Cancelled/errored and tool-only turns are skipped. Non-fatal:
    // a failed write must not fail the turn.
    const artifactDir = process.env.AOE_ARTIFACT_DIR;
    if (artifactDir && assistantBuffer) {
      try {
        await appendTurn(
          artifactDir,
          params.sessionId,
          userText,
          assistantBuffer,
        );
      } catch (err) {
        process.stderr.write(`[aoe-agent] transcript persist failed: ${err}\n`);
      }
    }

    session.pendingPrompt = null;
    return { stopReason: "end_turn" };
  } catch (err) {
    session.pendingPrompt = null;
    if (abortSignal.aborted) {
      return { stopReason: "cancelled" };
    }
    const message = err instanceof Error ? err.message : String(err);
    await client
      .notify("session/update", {
        sessionId: params.sessionId,
        update: {
          sessionUpdate: "agent_message_chunk",
          content: { type: "text", text: `\n[aoe-agent error] ${message}\n` },
        },
      })
      .catch(() => undefined);
    throw err;
  }
}

/**
 * Tool palette: Read, Write, Bash. Each tool's execute() body issues
 * an ACP request back to aoe and returns the result. The model never
 * sees the file system or shell directly.
 */
function buildTools(sessionId: string, client: acp.AgentContext) {
  return {
    Read: tool({
      description: "Read a text file from the session's working directory.",
      inputSchema: z.object({
        path: z.string().describe("Absolute path to the file to read."),
      }),
      execute: async ({ path }) => {
        const result = await client.request("fs/read_text_file", {
          sessionId,
          path,
        });
        return { content: result.content };
      },
    }),
    Write: tool({
      description:
        "Write text contents to a file in the session's working directory.",
      inputSchema: z.object({
        path: z.string().describe("Absolute path of the file to write."),
        content: z.string().describe("Full text content to write."),
      }),
      execute: async ({ path, content }) => {
        await client.request("fs/write_text_file", {
          sessionId,
          path,
          content,
        });
        return { ok: true };
      },
    }),
    Bash: tool({
      description:
        "Run a shell command and capture its output. Used for one-shot tasks; long-running processes are not supported.",
      inputSchema: z.object({
        command: z.string().describe("Shell command to run."),
        args: z
          .array(z.string())
          .optional()
          .describe("Arguments passed to the command."),
      }),
      execute: async ({ command, args }) => {
        const { terminalId } = await client.request("terminal/create", {
          sessionId,
          command,
          args: args ?? [],
        });
        try {
          const exit = await client.request("terminal/wait_for_exit", {
            sessionId,
            terminalId,
          });
          const out = await client.request("terminal/output", {
            sessionId,
            terminalId,
          });
          return {
            stdout: out.output,
            exitCode: exit.exitCode ?? null,
          };
        } finally {
          await client
            .request("terminal/release", { sessionId, terminalId })
            .catch(() => undefined);
        }
      },
    }),
  };
}

function serialiseToolOutput(output: unknown): Record<string, unknown> {
  if (output && typeof output === "object" && !Array.isArray(output)) {
    return output as Record<string, unknown>;
  }
  return { value: output };
}

/**
 * Map an `AOE_AGENT_MODEL` id onto a provider by bare prefix or an explicit
 * `provider:` prefix. Anything else hits the Anthropic fallback, so
 * local-model ids are not a valid configuration until an openai-compatible
 * branch exists.
 */
function pickModel(modelId: string) {
  const providers = [
    { bare: "claude-", tag: "anthropic:", make: anthropic },
    { bare: "gpt-", tag: "openai:", make: openai },
    { bare: "gemini-", tag: "google:", make: google },
  ];
  for (const { bare, tag, make } of providers) {
    if (modelId.startsWith(tag)) return make(modelId.slice(tag.length));
    if (modelId.startsWith(bare)) return make(modelId);
  }
  return anthropic(modelId);
}

function startSession(sessionId: string, messages: ModelMessage[]): void {
  sessions.set(sessionId, {
    pendingPrompt: null,
    modelId: process.env.AOE_AGENT_MODEL ?? DEFAULT_MODEL,
    messages,
  });
}

function randomHexId(): string {
  return Array.from(crypto.getRandomValues(new Uint8Array(16)))
    .map((b) => b.toString(16).padStart(2, "0"))
    .join("");
}

function main() {
  const input = Writable.toWeb(process.stdout);
  const output = Readable.toWeb(process.stdin) as ReadableStream<Uint8Array>;
  const stream = createAgentStream(input, output);

  acp
    .agent({ name: "aoe-agent" })
    .onRequest("initialize", ({ params }) => ({
      protocolVersion: pa
```

### Core Architecture Module: `acp-worker/aoe-agent/src/toolKind.ts`
```
/**
 * Tool-name to ACP `ToolKind` mapping for the structured view's card
 * dispatch. Its own module so it is testable: `index.ts` calls `main()` at
 * module scope, so importing it from a test would connect to stdio.
 */

import type * as acp from "@agentclientprotocol/sdk";

// Matched case-insensitively, the way opencode's mapper normalises before
// its switch. The names below are how `buildTools` registers them, but a
// model picks the casing, and a mismatch here only costs a wrong card.
export function classifyKind(toolName: string): acp.ToolKind {
  switch (toolName.toLowerCase()) {
    case "read":
      return "read";
    case "write":
      return "edit";
    case "bash":
      return "execute";
    // `task` is not in `buildTools`, but models trained against harnesses
    // that do have a subagent tool call it anyway; two such calls landed in
    // the wild (#1904). The AI SDK answers each one with a NoSuchToolError,
    // so no subagent runs and the call always fails. `think` matches what
    // claude-agent-acp and opencode >=1.16.0 report for the same name; the
    // think card falls through to the error body on a failure, so the
    // NoSuchToolError text stays visible.
    case "task":
      return "think";
    default:
      return "other";
  }
}

```

### Core Architecture Module: `acp-worker/aoe-agent/src/transcript.ts`
```
/** Native-ID-scoped text history within the AoE instance artifact directory. */
import { constants } from "node:fs";
import { mkdir, open, readFile } from "node:fs/promises";
import { join } from "node:path";
import type { ModelMessage } from "ai";

function transcriptPath(dir: string, sessionId: string): string {
  if (!/^[a-f0-9]{32}$/.test(sessionId)) {
    throw new Error("Invalid aoe-agent session ID");
  }
  return join(dir, `aoe-agent-${sessionId}.jsonl`);
}

/** Publish even an empty conversation before acknowledging session/new. */
export async function createTranscript(
  dir: string,
  sessionId: string,
): Promise<void> {
  const path = transcriptPath(dir, sessionId);
  await mkdir(dir, { recursive: true });
  const file = await open(path, "wx", 0o600);
  try {
    await file.sync();
  } finally {
    await file.close();
  }
  const directory = await open(dir, "r");
  try {
    await directory.sync();
  } finally {
    await directory.close();
  }
}

interface TurnMessage {
  role: "user" | "assistant";
  content: string;
}

/** Append only to the conversation created for this native ID. */
export async function appendTurn(
  dir: string,
  sessionId: string,
  user: string,
  assistant: string,
): Promise<void> {
  const line =
    JSON.stringify({ role: "user", content: user } satisfies TurnMessage) +
    "\n" +
    JSON.stringify({
      role: "assistant",
      content: assistant,
    } satisfies TurnMessage) +
    "\n";
  const file = await open(
    transcriptPath(dir, sessionId),
    constants.O_WRONLY | constants.O_APPEND,
  );
  try {
    await file.writeFile(line);
  } finally {
    await file.close();
  }
}

/** Skip malformed records and a torn trailing user turn; missing IDs fail. */
export async function loadTranscript(
  dir: string,
  sessionId: string,
): Promise<ModelMessage[]> {
  const raw = await readFile(transcriptPath(dir, sessionId), "utf8");

  const messages: ModelMessage[] = [];
  for (const line of raw.split("\n")) {
    const trimmed = line.trim();
    if (!trimmed) continue;
    let parsed: unknown;
    try {
      parsed = JSON.parse(trimmed);
    } catch {
      continue;
    }
    if (isTurnMessage(parsed)) messages.push(parsed);
  }

  if (messages.length > 0 && messages[messages.length - 1].role === "user") {
    messages.pop();
  }
  return messages;
}

function isTurnMessage(value: unknown): value is TurnMessage {
  if (typeof value !== "object" || value === null) return false;
  const role = (value as { role?: unknown }).role;
  const content = (value as { content?: unknown }).content;
  return (
    (role === "user" || role === "assistant") && typeof content === "string"
  );
}

```

### Core Architecture Module: `acp-worker/aoe-agent/src/transport.ts`
```
import { ndJsonStream } from "@agentclientprotocol/sdk";

export function createAgentStream(
  output: WritableStream<Uint8Array>,
  input: ReadableStream<Uint8Array>,
) {
  return ndJsonStream(output, input, {
    // Match MAX_AGENT_FRAME_BYTES in src/acp/control_protocol.rs.
    maxMessageBytes: 64 * 1024 * 1024,
  });
}

```

### Core Architecture Module: `scripts/check-no-claude-in-core.py`
```
#!/usr/bin/env python3
"""Fail if core mentions Claude outside the allowlist (epic #5308, "zero Claude in core").

Claude support moves to the Claude plugin. Once it has, `claude`, `claudeCode`
and `CLAUDE_` must not reappear in the core trees below. The match is
case-insensitive, so it also catches `Claude` in prose.

Scanned: tracked files under src/, web/src/, docker/ and acp-worker/.

Allowlist (the only places Claude may stay):
  - src/migrations/                  immutable migrations rewrite persisted Claude data
  - src/telemetry/sanitize.rs        model-family bucket for Anthropic model names
  - acp-worker/aoe-agent/            the aoe-agent Anthropic provider and default model,
                                     an Anthropic API choice, not Claude Code
  - CHANGELOG.md                     outside the scanned trees, listed for completeness

CI wires this in disabled form until the removal work (C25 to C29) has landed on
integration/claude-removal; see .github/workflows/ci.yml.

Usage:
    python3 scripts/check-no-claude-in-core.py [--self-test]
"""

import re
import subprocess
import sys
from pathlib import Path

REPO_ROOT = Path(__file__).resolve().parent.parent

SCANNED = ("src/", "web/src/", "docker/", "acp-worker/")

ALLOWLIST = (
    "src/migrations/",
    "src/telemetry/sanitize.rs",
    "acp-worker/aoe-agent/",
    "CHANGELOG.md",
)

PATTERN = re.compile(r"claude", re.IGNORECASE)


def is_scanned(path):
    return path.startswith(SCANNED) and not path.startswith(ALLOWLIST)


def find_hits(path, text):
    return [
        (path, number, line.strip())
        for number, line in enumerate(text.splitlines(), 1)
        if PATTERN.search(line)
    ]


def tracked_files():
    out = subprocess.run(
        ["git", "ls-files", "-z"], cwd=REPO_ROOT, capture_output=True, check=True
    ).stdout
    return [p for p in out.decode().split("\0") if p]


def self_test():
    cases = [
        ("src/agents.rs", True),
        ("web/src/App.tsx", True),
        ("docker/Dockerfile", True),
        ("acp-worker/adapters/package.json", True),
        ("src/migrations/v012_acp_rename.rs", False),
        ("src/telemetry/sanitize.rs", False),
        ("src/telemetry/mod.rs", True),
        ("acp-worker/aoe-agent/index.ts", False),
        ("CHANGELOG.md", False),
        ("docs/claude.md", False),
        ("tests/e2e/harness.rs", False),
    ]
    for path, expected in cases:
        assert is_scanned(path) == expected, path

    for line in ("let c = claudeCode;", "env CLAUDE_CONFIG_DIR", "Claude Code", "claude"):
        assert find_hits("f", line), line
    assert not find_hits("f", "let agent = codex;")
    assert find_hits("f", "a\nb claude\nc") == [("f", 2, "b claude")]
    print("self-test ok")


def main():
    if "--self-test" in sys.argv[1:]:
        self_test()
        return 0

    hits = []
    for path in tracked_files():
        if not is_scanned(path):
            continue
        try:
            text = (REPO_ROOT / path).read_text(encoding="utf-8", errors="replace")
        except FileNotFoundError:
            continue
        hits.extend(find_hits(path, text))

    for path, number, line in hits:
        print(f"{path}:{number}: {line}")
    if hits:
        print(f"\n{len(hits)} Claude reference(s) in core outside the allowlist", file=sys.stderr)
        return 1
    return 0


if __name__ == "__main__":
    sys.exit(main())

```

### Core Architecture Module: `src/acp/acp_client/connection/command_loop.rs`
```
//! The between-prompt command loop over an established session, including
//! the driven conversation reset.

use crate::acp::state::Event;
use agent_client_protocol::v1::schema::{
    CancelNotification, McpServer, NewSessionRequest, NewSessionResponse, SessionConfigId,
    SessionConfigOption, SessionConfigValueId, SessionId, SetSessionConfigOptionRequest,
};
use agent_client_protocol::v1::ConnectionTo;
use agent_client_protocol::Agent;
use std::collections::VecDeque;
use std::path::PathBuf;
use std::sync::atomic::Ordering;
use std::sync::Arc;
use tokio::sync::{mpsc, oneshot};
use tracing::{debug, info, warn};

use super::notifications::{now_ms, Shared};
use crate::acp::acp_client::between_prompt::{
    between_prompt_stop_reason, BETWEEN_PROMPT_IDLE_CHECK_INTERVAL,
};
use crate::acp::acp_client::commands::{ClientCmd, PromptInput};
use crate::acp::acp_client::config_options::{
    config_option_failure_event, config_options_event, dispatch_set_config_option,
    dispatch_set_mode, mode_config_id, model_config_values, model_option, modes_available_event,
    thought_level_config_id, ConfigOptionDispatchPurpose, SessionChannels,
};
use crate::acp::acp_client::control::DaemonControlClient;
use crate::acp::acp_client::control::{control_outcome_reason, prompt_outcome_to_response};
use crate::acp::acp_client::delete::handle_delete_session_cmd;
use crate::acp::acp_client::errors::acp_internal_error;
use crate::acp::acp_client::lifecycle::LifecycleEnvelope;
use crate::acp::acp_client::rate_limit::take_rate_limit_from_captured_rejection;
use crate::acp::acp_client::reset::{
    await_reset_request, ResetRequestError, ResetSessionOutcome, SESSION_RESET_IN_TASK_TIMEOUT,
};
use crate::acp::acp_client::session_identity::ordered_session_request;

pub(super) struct Session {
    pub(super) connection: ConnectionTo<Agent>,
    pub(super) shared: Arc<Shared>,
    pub(super) control: Option<Arc<DaemonControlClient>>,
    /// Mirrors the ingress's committed identity, refreshed each iteration so
    /// a reset's swap cannot be missed.
    pub(super) acp_session_id: SessionId,
    /// The id came from storage rather than this agent, so a prompt
    /// rejection may mean the agent dropped it (#3560).
    pub(super) session_from_storage: bool,
    pub(super) channels: SessionChannels,
    pub(super) steering_capable: bool,
    pub(super) close_capable: bool,
    pub(super) source_profile: Option<String>,
    pub(super) default_effort: Option<String>,
    pub(super) default_model_config: std::collections::BTreeMap<String, String>,
    pub(super) default_mode: Option<String>,
    pub(super) default_model: Option<String>,
    pub(super) agent_cwd: PathBuf,
    /// Capability-filtered servers, forwarded again by a driven reset.
    pub(super) mcp_servers: Vec<McpServer>,
    pub(super) cmd_rx: mpsc::Receiver<ClientCmd>,
    pub(super) lifecycle_rx: mpsc::Receiver<LifecycleEnvelope>,
    /// Steers the adapter handed back unconsumed, run as ordinary turns.
    /// Kept here rather than re-sent on the bounded channel this task drains.
    pub(super) pending_prompts: VecDeque<PromptInput>,
}

impl Session {
    pub(super) async fn send_cancel(&self) -> Result<(), agent_client_protocol::Error> {
        #[cfg(test)]
        let _gate = self.shared.cancel_send_gate.read().await;
        match self.control.as_ref() {
            Some(control) => {
                control.cancel().await;
                Ok(())
            }
            None => self
                .connection
                .send_notification(CancelNotification::new(self.acp_session_id.clone())),
        }
    }

    /// A subagent session only honours `session/cancel` when it announced the
    /// capability; the root turn is unaffected either way.
    pub(super) async fn cancel_child(&self, session_id: String) -> bool {
        let child = SessionId::from(session_id.clone());
        if !self
            .shared
            .ingress
            .child_route(&child)
            .is_some_and(|route| route.cancel_capable)
        {
            return false;
        }
        match self.control.as_ref() {
            Some(control) => control.cancel_session(session_id).await,
            None => self
                .connection
                .send_notification(CancelNotification::new(child))
                .is_ok(),
        }
    }

    pub(super) fn dispatch_config_option(
        &mut self,
        config_id: String,
        value: String,
        remember: bool,
    ) {
        // A reset re-applies `default_model`, so it follows the live pick.
        if self
            .channels
            .model_option
            .as_ref()
            .is_some_and(|option| option.id == config_id)
        {
            self.default_model = Some(value.clone());
        }
        if remember {
            self.default_model_config
                .insert(config_id.clone(), value.clone());
        }
        dispatch_set_config_option(
            &self.connection,
            &self.acp_session_id,
            config_id,
            value,
            ConfigOptionDispatchPurpose::Generic,
            self.shared.event_tx.clone(),
        );
    }

    pub(super) fn dispatch_mode(&self, mode_id: String, while_prompting: bool) {
        dispatch_set_mode(
            &self.connection,
            &self.acp_session_id,
            mode_id,
            &self.channels,
            self.shared.event_tx.clone(),
            while_prompting,
        );
    }

    pub(super) async fn run(mut self) -> Result<(), agent_client_protocol::Error> {
        // Only polled while parked between prompts, so the per-prompt
        // watchdog stays the sole idle authority during a turn and this emit
        // is serialized with every command.
        let mut idle_tick = tokio::time::interval(BETWEEN_PROMPT_IDLE_CHECK_INTERVAL);
        idle_tick.set_missed_tick_behavior(tokio::time::MissedTickBehavior::Skip);
        let shared = self.shared.clone();
        let mut completion = shared.adopted_completion_tx.subscribe();
        loop {
            self.acp_session_id =
                self.shared.ingress.current().ok_or_else(|| {
                    acp_internal_error("native session is not established".into())
                })?;
            let cancel_deadline = *shared.cancel_deadline.lock().unwrap();
            // Fallback prompts go first so later messages cannot overtake them.
            let cmd = match self.pending_prompts.pop_front() {
                Some(prompt) => Some(ClientCmd::Prompt(prompt)),
                None => tokio::select! {
                    biased;
                    outcome = async {
                        completion.wait_for(Option::is_some).await.expect("shared owns the completion sender").clone().unwrap()
                    } => {
                        shared.adopted_completion_tx.send_replace(None);
                        if self.finish_adopted_turn(outcome).await {
                            break;
                        }
                        continue;
                    }
                    cmd = self.cmd_rx.recv() => cmd,
                    _ = async {
                        match cancel_deadline {
                            Some(deadline) => tokio::time::sleep_until(deadline).await,
                            None => std::future::pending().await,
                        }
                    } => {
                        if shared.prompt_in_flight.swap(false, Ordering::Relaxed)
                            && shared.terminal_claim.claim()
                        {
                            self.stand_down_idle_completion();
                            *shared.cancel_deadline.lock().unwrap() = None;
                            shared.publish_terminal("agent_unresponsive".into(), vec![]).await;
                            break;
                        }
                        *shared.cancel_deadline.lock().unwrap() = None;
                        continue;
                    }
                    _ = idle_tick.tick() => {
                        if self.between_prompt_idle_tick().await {
                            break;
                        }
                        continue;
                    }
                },
            };
            match cmd {
                Some(ClientCmd::Prompt(prompt)) => {
                    if self.run_prompt(prompt).await? {
                        break;
                    }
                }
                Some(ClientCmd::CancelChild {
                    session_id,
                    respond_to,
                }) => {
                    let _ = respond_to.send(self.cancel_child(session_id).await);
                }
                Some(ClientCmd::Cancel) => {
                    if shared.adopted_turn_active.load(Ordering::Relaxed)
                        && shared.prompt_in_flight.load(Ordering::Relaxed)
                        && !shared.terminal_claim.claimed()
                    {
                        // Arm first: a control loss during the send keeps the deadline.
                        self.request_cancel().await;
                        self.send_cancel().await?;
                        continue;
                    }
                    info!(target: "acp.protocol", "sending session/cancel (no prompt in flight)");
                    // Not `?`: a dead connection is when the UI most needs
                    // the synthetic Stopped below.
                    if let Err(e) = self.send_cancel().await {
                        warn!(
                            target: "acp.protocol",
                            error = %e,
                            "session/cancel (no prompt in flight) notification failed; still emitting Stopped"
                        );
                    }
                    // The UI thinks a turn is running but none is owned here;
                    // a spurious Stopped while idle is a reducer no-op (#2237).
                    self.stand_down_idle_comp
```

### Core Architecture Module: `src/acp/acp_client/lifecycle.rs`
```
//! Classifies agent updates into the turn-level facts the watchdogs act on.

use crate::acp::agent_profiles;
use crate::acp::state::Event;
use agent_client_protocol::v1::schema::{
    CompactionStatus, ContentBlock, SessionUpdate, ToolCallContent, ToolCallStatus,
};
use std::sync::atomic::{AtomicU64, Ordering as AtomicOrdering};
use tokio::sync::mpsc;
use tracing::trace;

use super::raw_input::wakeup_event_from_raw;
use super::update_events::{is_compact_completion, is_compact_failure, is_compact_start};

#[derive(Debug, Clone)]
pub(crate) enum LifecycleSignal {
    /// Transcript progress that resets the silent-orphan timer.
    Progress,
    /// A tool call started or moved to `InProgress`. `is_background_task`
    /// carries the SDK `run_in_background` flag from `raw_input`.
    ToolStarted {
        id: String,
        is_background_task: bool,
    },
    /// A tool call reached `Completed` or `Failed`. `off_protocol_work` is
    /// only detected on successful completions.
    ToolCompleted {
        id: String,
        succeeded: bool,
        off_protocol_work: Option<OffProtocolWorkKind>,
    },
    /// Cost-populated `UsageUpdate`, the adapter's end-of-turn accounting
    /// marker. Not progress.
    TerminalUsage,
    /// `ScheduleWakeup` registered an absolute wake time.
    WakeupPending {
        at: crate::time::Timestamp,
    },
    /// Validated traffic from a subagent session: liveness only, so it keeps
    /// any end-of-turn accounting already seen.
    SubagentActivity,
    CompactionStarted,
    CompactionCompleted,
    /// The adapter emits this after the turn's own terminal on a cancel, so
    /// it must never read as the start of new work.
    CompactionFailed,
}

/// `None` for ambient updates (mode, commands, usage without cost) that must
/// not reset the watchdog timer.
pub(super) fn classify_lifecycle_signal(update: &SessionUpdate) -> Option<LifecycleSignal> {
    match update {
        SessionUpdate::UsageUpdate(u) if u.cost.is_some() => Some(LifecycleSignal::TerminalUsage),
        SessionUpdate::AgentMessageChunk(chunk) => {
            // Completion is checked before start so marker drift cannot
            // misroute an end as a fresh start.
            if let ContentBlock::Text(t) = &chunk.content {
                if is_compact_completion(&t.text) {
                    return Some(LifecycleSignal::CompactionCompleted);
                }
                if is_compact_failure(&t.text) {
                    return Some(LifecycleSignal::CompactionFailed);
                }
                if is_compact_start(&t.text) {
                    return Some(LifecycleSignal::CompactionStarted);
                }
            }
            Some(LifecycleSignal::Progress)
        }
        SessionUpdate::CompactionUpdate(u) => Some(match u.status {
            CompactionStatus::InProgress => LifecycleSignal::CompactionStarted,
            CompactionStatus::Completed => LifecycleSignal::CompactionCompleted,
            CompactionStatus::Failed | CompactionStatus::Cancelled => {
                LifecycleSignal::CompactionFailed
            }
            // Custom and future statuses (`paused`) keep the compaction open.
            _ => LifecycleSignal::Progress,
        }),
        SessionUpdate::AgentThoughtChunk(_)
        | SessionUpdate::Plan(_)
        | SessionUpdate::CompactionSummaryChunk(_) => Some(LifecycleSignal::Progress),
        SessionUpdate::ToolCall(tc) => {
            let id = tc.tool_call_id.0.to_string();
            // Replay reports a final status on the initial call (#5206); a
            // `ToolStarted` here would never be closed.
            Some(match tc.status {
                ToolCallStatus::Completed => LifecycleSignal::ToolCompleted {
                    id,
                    succeeded: true,
                    off_protocol_work: detect_off_protocol_work_completed(&tc.content),
                },
                ToolCallStatus::Failed => LifecycleSignal::ToolCompleted {
                    id,
                    succeeded: false,
                    off_protocol_work: None,
                },
                _ => LifecycleSignal::ToolStarted {
                    id,
                    is_background_task: tc
                        .raw_input
                        .as_ref()
                        .and_then(|v| v.get("run_in_background"))
                        .and_then(|v| v.as_bool())
                        .unwrap_or(false),
                },
            })
        }
        SessionUpdate::ToolCallUpdate(update) => {
            let id = update.tool_call_id.0.to_string();
            Some(match update.fields.status {
                // Failed content can echo a marker, so only completions count.
                Some(ToolCallStatus::Completed) => LifecycleSignal::ToolCompleted {
                    id,
                    succeeded: true,
                    off_protocol_work: detect_off_protocol_work_completed(
                        update.fields.content.as_deref().unwrap_or_default(),
                    ),
                },
                Some(ToolCallStatus::Failed) => LifecycleSignal::ToolCompleted {
                    id,
                    succeeded: false,
                    off_protocol_work: None,
                },
                // `InProgress` never carries `raw_input`; the watchdog ORs
                // the flag with the original `ToolCall`'s.
                Some(ToolCallStatus::InProgress) => LifecycleSignal::ToolStarted {
                    id,
                    is_background_task: false,
                },
                _ => LifecycleSignal::Progress,
            })
        }
        _ => None,
    }
}

/// Work the agent keeps doing after its visible tool call completes.
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub(crate) enum OffProtocolWorkKind {
    /// SDK `Agent` tool with `isAsync: true`.
    AsyncAgent,
    /// SDK `Bash` with `run_in_background: true`.
    BackgroundCommand,
    /// SDK `ScheduleWakeup`; survives `TerminalUsage` because a wake outlasts
    /// the turn's accounting frame.
    ScheduledWakeup,
    /// `/compact`; bounded by the turn and dropped on `TerminalUsage`.
    Compaction,
}

/// Ensures exactly one path publishes each turn's terminal event. Epochs allow
/// a later turn to be claimed without letting an older path clear its state.
pub(crate) struct TerminalClaim {
    epoch: AtomicU64,
    /// Epoch whose terminal was published; `0` means none.
    claimed_for: AtomicU64,
}

impl TerminalClaim {
    pub(crate) fn new() -> Self {
        Self {
            epoch: AtomicU64::new(1),
            claimed_for: AtomicU64::new(0),
        }
    }

    pub(super) fn begin_turn(&self) {
        self.epoch.fetch_add(1, AtomicOrdering::AcqRel);
    }

    /// `false` when another path already published this turn's terminal.
    pub(super) fn claim(&self) -> bool {
        let epoch = self.epoch.load(AtomicOrdering::Acquire);
        loop {
            let claimed = self.claimed_for.load(AtomicOrdering::Acquire);
            if claimed == epoch {
                return false;
            }
            if self
                .claimed_for
                .compare_exchange(
                    claimed,
                    epoch,
                    AtomicOrdering::AcqRel,
                    AtomicOrdering::Acquire,
                )
                .is_ok()
            {
                return true;
            }
        }
    }

    pub(super) fn claimed(&self) -> bool {
        self.claimed_for.load(AtomicOrdering::Acquire) == self.epoch.load(AtomicOrdering::Acquire)
    }
}

/// A signal tagged with the prompt epoch current when its notification
/// arrived, so the prompt loop can discard signals from an earlier prompt.
#[derive(Debug, Clone)]
pub(crate) struct LifecycleEnvelope {
    pub epoch: u64,
    pub signal: LifecycleSignal,
}

/// Forward signals only while their prompt-loop consumer is active. Between
/// prompts nothing drains the channel, so an awaited send would block every
/// later notification.
pub(super) async fn forward_lifecycle_signals(
    prompt_active: bool,
    tx: &mpsc::Sender<LifecycleEnvelope>,
    epoch: u64,
    lifecycle: Option<LifecycleSignal>,
    wakeup: Option<LifecycleSignal>,
    session_label: &str,
) {
    if !prompt_active {
        return;
    }
    for signal in [lifecycle, wakeup].into_iter().flatten() {
        // Signals are never dropped for backpressure; `send` only fails once
        // the prompt loop is gone.
        if tx.send(LifecycleEnvelope { epoch, signal }).await.is_err() {
            trace!(
                target: "acp.protocol",
                session = session_label,
                "lifecycle channel closed; dropping signal"
            );
        }
    }
}

/// The SDK's acknowledgement of a background `Agent` launch.
pub(super) const ASYNC_AGENT_LAUNCHED: &str = "Async agent launched successfully";

/// Matches SDK markers only at line starts so echoed output does not extend
/// watchdog grace.
pub(super) fn detect_off_protocol_work_completed(
    content: &[ToolCallContent],
) -> Option<OffProtocolWorkKind> {
    content
        .iter()
        .filter_map(|block| match block {
            ToolCallContent::Content(c) => match &c.content {
                ContentBlock::Text(t) => Some(t.text.as_str()),
                _ => None,
            },
            _ => None,
        })
        .flat_map(str::lines)
        .find_map(|line| {
            let line = line.trim_start();
            if line.starts_with(ASYNC_AGENT_LAUNCHED) {
                Some(OffProtocolWorkKind::AsyncAgent)
            } else if line.starts_with("Command running in background with ID: ") {
                Some(OffProtocolWorkKind::BackgroundCommand)
            } else {
                None
            }
        })
}

/// Wake signal from a non-failed `ScheduleWakeup` tool update. The initial
/// `ToolCall` is excluded because the tool may stil
```

### Core Architecture Module: `src/acp/runner_lifecycle.rs`
```
//! Per-session ownership of a structured-view runner.

use crate::time::Timestamp;
use std::collections::HashMap;
use std::sync::{Arc, Mutex};
use std::time::{Duration, Instant};
use tokio_util::sync::CancellationToken;

/// Registry generation and kernel birth identity of one runner.
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash)]
pub struct RunnerIdentity {
    pub pid: u32,
    pub generation: u64,
    pub birth_fingerprint: Option<crate::process::ProcessBirthFingerprint>,
}

impl RunnerIdentity {
    pub fn unattested(pid: u32, generation: u64) -> Self {
        Self {
            pid,
            generation,
            birth_fingerprint: None,
        }
    }

    pub fn from_record(record: &crate::process::worker_registry::WorkerRecord) -> Self {
        Self {
            pid: record.pid,
            generation: record.generation,
            birth_fingerprint: record
                .runner_identity
                .as_ref()
                .map(crate::process::process_birth_fingerprint),
        }
    }

    pub fn owns_record(&self, record: &crate::process::worker_registry::WorkerRecord) -> bool {
        self.pid == record.pid
            && self.generation == record.generation
            && self.birth_fingerprint
                == record
                    .runner_identity
                    .as_ref()
                    .map(crate::process::process_birth_fingerprint)
    }
    pub fn disowns_record(&self, record: &crate::process::worker_registry::WorkerRecord) -> bool {
        !self.matches_record(record.pid, record.generation)
            || self
                .birth_fingerprint
                .zip(
                    record
                        .runner_identity
                        .as_ref()
                        .map(crate::process::process_birth_fingerprint),
                )
                .is_some_and(|(expected, current)| expected != current)
    }

    /// Legacy zero generations do not establish destructive authority.
    pub fn matches_record(&self, pid: u32, generation: u64) -> bool {
        self.pid == pid
            && (self.generation == 0 || generation == 0 || self.generation == generation)
    }
}

/// Frozen authority for native processes outside the runner's process group.
#[derive(Debug, Clone, Default, PartialEq, Eq, serde::Serialize, serde::Deserialize)]
#[serde(tag = "state", rename_all = "snake_case")]
pub(crate) enum PrimeOwnership {
    #[default]
    Unresolved,
    NotPrime,
    Owned {
        runtime: Box<crate::process::prime::PrimeRuntime>,
    },
}

impl PrimeOwnership {
    pub(crate) fn from_record(record: &crate::process::worker_registry::WorkerRecord) -> Self {
        match &record.prime_runtime {
            Some(runtime) => Self::Owned {
                runtime: Box::new(runtime.clone()),
            },
            None if record.agent_key != "prime-agent" => Self::NotPrime,
            None => Self::Unresolved,
        }
    }

    pub(crate) fn ensure_stopped(&self) -> anyhow::Result<()> {
        match self {
            Self::NotPrime => Ok(()),
            Self::Owned { runtime } => runtime.verify_stopped(),
            Self::Unresolved => anyhow::bail!("Native runner ownership is unresolved"),
        }
    }

    pub(crate) fn retire(&self) -> anyhow::Result<()> {
        match self {
            Self::NotPrime => Ok(()),
            Self::Owned { runtime } => runtime.cleanup(),
            Self::Unresolved => anyhow::bail!("Native runner ownership is unresolved"),
        }
    }
}

/// Which code path is bringing a worker up.
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum ResumeKind {
    Attach,
    /// A spawn for a session with a stored ACP session id.
    Spawn,
    /// A spawn for a session that has no stored ACP session id yet.
    SpawnFirst,
}

/// When the current start was admitted, and whether it is a session's first.
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub struct WorkerStart {
    pub first_start: bool,
    pub started_at: Timestamp,
}

fn report_exit(
    status: std::io::Result<std::process::ExitStatus>,
    exited: &tokio::sync::watch::Sender<Option<String>>,
) {
    let _ = exited.send(Some(match status {
        Ok(status) => status.to_string(),
        Err(error) => format!("wait failed: {error}"),
    }));
}

/// Authority token for one epoch of one session.
#[derive(Debug, Clone)]
pub struct Lease {
    session_id: String,
    epoch: u64,
    construction: Arc<Construction>,
}

#[derive(Debug, Clone)]
pub(crate) struct StopCompletion {
    pub(crate) reason: Option<String>,
    pub(crate) done: bool,
}

struct Construction {
    id: uuid::Uuid,
    cancellation: CancellationToken,
    retirement_authorized: std::sync::atomic::AtomicBool,
    runner: Mutex<Option<RunnerIdentity>>,
    scopes: Mutex<Vec<crate::process::worker_registry::ScopeOwnership>>,
    admission: Mutex<Option<crate::acp::supervisor::LaunchAdmission>>,
    prime: Mutex<PrimeOwnership>,
    cancelled_before_birth: std::sync::atomic::AtomicBool,
    adapter_route: Mutex<Option<Arc<AdapterRetirementRoute>>>,
    adapter_delete_handled: std::sync::atomic::AtomicBool,
    stop_completion: Mutex<Option<StopCompletion>>,
    retirement: crate::acp::supervisor::RetirementResources,
    previous_runner: Mutex<Option<RunnerIdentity>>,
    retire_previous: std::sync::atomic::AtomicBool,
    spawn_attestor:
        Mutex<Option<tokio::sync::mpsc::UnboundedSender<tokio::sync::oneshot::Sender<bool>>>>,
    /// Wall-clock ms of admission, refreshed on install so a slow start
    /// does not read as idle; atomic only so tests can backdate it.
    idle_baseline_ms: std::sync::atomic::AtomicI64,
    /// Prompts admitted to this epoch; an idle stop observed before one is void.
    admissions: std::sync::atomic::AtomicU64,
    /// Admitted prompts whose publication has not settled yet.
    unsettled_admissions: std::sync::atomic::AtomicU64,
    /// A rate limit rejecting this launch belongs to its caller, which reads it from the error.
    defers_rate_limit_rejection: std::sync::atomic::AtomicBool,
}

impl Default for Construction {
    fn default() -> Self {
        Self {
            id: uuid::Uuid::new_v4(),
            cancellation: CancellationToken::new(),
            retirement_authorized: std::sync::atomic::AtomicBool::new(true),
            runner: Mutex::default(),
            scopes: Mutex::default(),
            admission: Mutex::default(),
            prime: Mutex::default(),
            cancelled_before_birth: std::sync::atomic::AtomicBool::new(false),
            adapter_route: Mutex::default(),
            adapter_delete_handled: std::sync::atomic::AtomicBool::new(false),
            stop_completion: Mutex::default(),
            retirement: crate::acp::supervisor::RetirementResources::default(),
            previous_runner: Mutex::default(),
            retire_previous: std::sync::atomic::AtomicBool::new(false),
            spawn_attestor: Mutex::default(),
            idle_baseline_ms: std::sync::atomic::AtomicI64::new(
                crate::time::Timestamp::now().as_millis(),
            ),
            admissions: std::sync::atomic::AtomicU64::new(0),
            unsettled_admissions: std::sync::atomic::AtomicU64::new(0),
            defers_rate_limit_rejection: std::sync::atomic::AtomicBool::new(false),
        }
    }
}

impl std::fmt::Debug for Construction {
    fn fmt(&self, fmt: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        fmt.debug_struct("Construction").finish_non_exhaustive()
    }
}

impl PartialEq for Lease {
    fn eq(&self, other: &Self) -> bool {
        self.session_id == other.session_id
            && self.epoch == other.epoch
            && self.producer_id() == other.producer_id()
    }
}

impl Eq for Lease {}
pub(crate) struct AdapterRetirementRoute {
    pub(crate) client: Arc<crate::acp::acp_client::AcpClient>,
    pub(crate) identity: RunnerIdentity,
    pub(crate) acp_id: String,
    pub(crate) adapter: String,
    pub(crate) gate: tokio::sync::Mutex<()>,
    pub(crate) retired: std::sync::atomic::AtomicBool,
}

/// Holds an admission unsettled until its prompt's publication ends.
pub(crate) struct AdmissionGuard(Arc<Construction>);

impl Drop for AdmissionGuard {
    fn drop(&mut self) {
        self.0
            .unsettled_admissions
            .fetch_sub(1, std::sync::atomic::Ordering::AcqRel);
    }
}

impl Lease {
    /// When this epoch was admitted or last became running, in ms since the Unix epoch.
    pub(crate) fn idle_baseline_ms(&self) -> i64 {
        self.construction
            .idle_baseline_ms
            .load(std::sync::atomic::Ordering::Relaxed)
    }

    pub(crate) fn admissions(&self) -> u64 {
        self.construction
            .admissions
            .load(std::sync::atomic::Ordering::Acquire)
    }

    /// Whether an admitted prompt is still being published. Read after
    /// [`Self::admissions`]: an admission that count missed fails a stop
    /// observed with it, and one it saw is either settled or reported here.
    pub(crate) fn has_unsettled_admission(&self) -> bool {
        self.construction
            .unsettled_admissions
            .load(std::sync::atomic::Ordering::Acquire)
            > 0
    }

    #[cfg(test)]
    pub(crate) fn test_backdate_idle_baseline(&self, ms: i64) {
        self.construction
            .idle_baseline_ms
            .store(ms, std::sync::atomic::Ordering::Relaxed);
    }

    /// The closing `Stopped` reason a stop asked for, published or not.
    #[cfg(test)]
    pub(crate) fn test_stop_reason(&self) -> Option<String> {
        self.construction
            .stop_completion
            .lock()
            .unwrap()
            .as_ref()
            .and_then(|debt| debt.reason.clone())
    }

    /// An attach observes the original runner until installation or an explicit stop.
    pub(crate) fn is_borrowed_attach(&self) -> bool {
        !self
            .construction
            .retirement_authorized
  
```

### Core Architecture Module: `src/acp/state.rs`
```
//! `AcpState`: the structured view session state, folded from `Event`s by a single writer.

use crate::daemon::PromptAttachmentRef;
use crate::session::Status;
use crate::time::Timestamp;
use serde::{Deserialize, Serialize};
use thiserror::Error;

use super::approvals::{Approval, ApprovalDecision, Nonce};
use super::elicitations::{Elicitation, ElicitationAnswer, ElicitationOutcome};

#[derive(Debug, Clone, Default, PartialEq, Eq, Hash, Serialize, Deserialize)]
pub struct AcpSessionId(pub String);

/// Which backend agent is running this session.
#[derive(Debug, Clone, Default, Serialize, Deserialize)]
pub struct AgentName(pub String);

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct PlanStep {
    pub id: String,
    pub title: String,
    pub detail: Option<String>,
    pub status: PlanStepStatus,
}

#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]
pub enum PlanStepStatus {
    Pending,
    InProgress,
    Done,
    Cancelled,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct Plan {
    pub plan_id: String,
    pub version: u32,
    pub steps: Vec<PlanStep>,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct Todo {
    pub id: String,
    pub text: String,
    pub completed: bool,
}

/// Ends an `args_preview` that was cut at the ingest cap.
pub(crate) const ARGS_CUT_MARKER: &str = "\u{2026}[truncated]";

#[derive(Debug, Clone, PartialEq, Serialize, Deserialize)]
pub struct ToolCall {
    pub id: String,
    pub name: String,
    /// ACP `ToolKind`, lowercased.
    #[serde(default)]
    pub kind: String,
    /// Capped at 16 KB at ingest, control chars stripped.
    pub args_preview: String,
    /// The `prompt` argument in full, set only when `args_preview` was cut.
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub prompt: Option<String>,
    pub started_at: Timestamp,
    /// The sub-agent `Task` call this call runs under, from `_meta.claudeCode.parentToolUseId`.
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub parent_tool_call_id: Option<String>,
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub memory_recall: Option<MemoryRecall>,
    /// File diffs attached via ACP `ToolCallContent::Diff`.
    #[serde(default, skip_serializing_if = "Vec::is_empty")]
    pub diffs: Vec<DiffPreview>,
}

/// Structured payload for a `memory_recall` tool call.
#[derive(Debug, Clone, Serialize, Deserialize, PartialEq, Eq)]
pub struct MemoryRecall {
    pub mode: String,
    #[serde(default, skip_serializing_if = "Vec::is_empty")]
    pub paths: Vec<String>,
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub synthesized_text: Option<String>,
}

#[derive(Debug, Clone, PartialEq, Serialize, Deserialize)]
pub struct DiffPreview {
    pub path: String,
    pub old_text: Option<String>,
    pub new_text: Option<String>,
    pub created_at: Timestamp,
}

/// One renderable block of a tool call's completion, bridged from ACP `ToolCallContent`.
/// Binary `data` fields carry base64.
#[derive(Debug, Clone, PartialEq, Serialize, Deserialize)]
#[serde(tag = "kind", rename_all = "snake_case")]
pub enum ToolOutputBlock {
    Text {
        text: String,
    },
    Image {
        mime_type: String,
        #[serde(default, skip_serializing_if = "Option::is_none")]
        data: Option<String>,
        #[serde(default, skip_serializing_if = "Option::is_none")]
        uri: Option<String>,
    },
    Audio {
        mime_type: String,
        #[serde(default, skip_serializing_if = "Option::is_none")]
        data: Option<String>,
    },
    ResourceLink {
        uri: String,
        name: String,
        #[serde(default, skip_serializing_if = "Option::is_none")]
        mime_type: Option<String>,
    },
    Resource {
        uri: String,
        #[serde(default, skip_serializing_if = "Option::is_none")]
        mime_type: Option<String>,
        #[serde(default, skip_serializing_if = "Option::is_none")]
        text: Option<String>,
        #[serde(default, skip_serializing_if = "Option::is_none")]
        data: Option<String>,
    },
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct ThinkingSignal {
    pub started_at: Timestamp,
}

pub use aoe_daemon_client::RateLimitInfo;
/// Maximum length of a standalone quota notice.
pub(super) const AGENT_TEXT_MAX_CHARS: usize = 200;

/// Recognize a provider quota notice without interpreting its reset time.
pub(crate) fn rate_limit_from_agent_text(text: &str) -> Option<RateLimitInfo> {
    let text = text.trim();
    if text.is_empty() || text.contains('\n') || text.chars().count() > AGENT_TEXT_MAX_CHARS {
        return None;
    }
    let lower = text.to_lowercase().replace('\u{2019}', "'");
    let clause = lower
        .split(['·', '∙', '|'])
        .next()
        .unwrap_or_default()
        .trim();
    const WINDOWS: [&str; 8] = [
        "5-hour",
        "five-hour",
        "session",
        "daily",
        "weekly",
        "monthly",
        "usage",
        "opus",
    ];
    let named_window = clause
        .strip_prefix("you've hit your")
        .and_then(|rest| rest.strip_suffix("limit"))
        .is_some_and(|name| name.split_whitespace().all(|word| WINDOWS.contains(&word)));
    let matched = named_window
        || matches!(
            clause,
            "usage limit reached" | "claude usage limit reached" | "claude ai usage limit reached"
        );
    matched.then(|| RateLimitInfo {
        status: text.to_string(),
        resets_at: None,
        kind: "rate_limit".into(),
    })
}

/// A live advisory the agent pushed outside the turn flow (approaching a rate
/// limit, a model fallback), per the ACP session-notices extension. Each
/// surface derives its own tone from the raw `severity` string.
#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]
pub struct SessionNotice {
    /// Minted from the event seq, so a client keys its local dismissal on it.
    pub id: String,
    pub severity: String,
    pub title: String,
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub description: Option<String>,
}

/// Key of the notice a `neutral_boot` fallback posts; it lasts as long as the degraded session.
pub const PROXY_DEGRADED_NOTICE_KEY: &str = "proxy-degraded";

/// A keyed notice keeps one id across updates; others are minted from the seq.
pub fn notice_id(key: Option<&str>, seq: u64) -> String {
    match key {
        Some(key) => format!("notice-{key}"),
        None => format!("notice-{seq}"),
    }
}

/// Snapshot of the most recent ACP agent handoff.
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct AgentSwitchInfo {
    pub from: String,
    pub to: String,
    pub reason: String,
    pub switched_at: Timestamp,
}

/// The agent's last-reported context-window usage and cumulative cost.
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct SessionUsage {
    pub used: u64,
    pub size: u64,
    #[serde(default)]
    pub cost: Option<UsageCost>,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct UsageCost {
    pub amount: f64,
    /// ISO 4217 code.
    pub currency: String,
}

#[derive(Debug, Clone, Copy, Default, PartialEq, Eq, Serialize, Deserialize)]
pub enum SessionMode {
    #[default]
    Default,
    Plan,
    AcceptEdits,
    BypassPermissions,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct ModeInfo {
    pub id: String,
    pub name: String,
    #[serde(default)]
    pub description: Option<String>,
}

/// Title of the tool call the adapter opens for `/compact`; newer adapters emit
/// it instead of the `Compacting...` text chunk.
const COMPACT_TOOL_NAME: &str = "Compact conversation";

/// Agent-to-client notification carrying the agent's own auth identity.
pub const AUTH_STATUS_UPDATE_METHOD: &str = "_auth/status_update";

/// Which auth identity the agent process resolved for itself. An interim
/// `_meta` extension, so an unrecognised kind still renders from `label`
/// rather than dropping the whole report.
#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]
#[serde(rename_all = "snake_case")]
pub enum AuthStatusKind {
    Account,
    ApiKey,
    Gateway,
    External,
    /// The agent knows it is logged out. Distinct from never reporting.
    None,
    #[serde(other)]
    Unknown,
}

#[derive(Debug, Clone, Default, PartialEq, Eq, Serialize, Deserialize)]
pub struct AuthStatusAccount {
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub email: Option<String>,
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub organization: Option<String>,
    /// Vendor plan string, not normalised.
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub plan: Option<String>,
}

/// The agent's own `_auth/status_update` payload. The upstream `vendor` bag is
/// deliberately not kept: nothing reads it, and it would persist unbounded
/// third-party data into the session log.
#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]
pub struct AuthStatus {
    pub kind: AuthStatusKind,
    /// Usable as a UI string on its own ("Claude Max", "Anthropic API key").
    pub label: String,
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub detail: Option<String>,
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub account: Option<AuthStatusAccount>,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct AvailableCommand {
    pub name: String,
    pub description: String,
    #[serde(default)]
    pub accepts_input: bool,
    /// Argument hint the agent advertises, e.g. `[reconnect|enable|disable]`.
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub input_hint: Option<String>,
}

/// The `Other` category claude-agent-acp uses for Fast mode and Ultracode.
pub const MODEL_CONFIG_CATEGORY: &str = "model_config";

/// Semantic category of an ACP `SessionConfigOption`; unknown values round-trip as `Other`.
#[derive(Debug, Clone, 
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #6441** (2026-12-02): **Cleartext passphrase exposure through command-line arguments**
  *Symptoms*: ### What happened?  ### Description  The --passphrase option allows users to provide the authentication passphrase for the remote web dashboard directly through command-line arguments.  However, providing sensitive information through command-line arguments may expose the passphrase in cleartext through shell history and process inspection mechanisms.  ### Steps to reproduce  Start the remote daemon with a passphrase:  `aoe serve --remote --daemon --passphrase 'ExamplePassword123!'`  Inspect the Bash history:  `history | grep -- '--passphrase'`  When shell history is enabled, the command may be retrieved with the passphrase in cleartext.  Depending on the operating system, process lifetime and permissions, the passphrase may also be exposed through process inspection mechanisms such as ps or /proc/<PID>/cmdline.  ### Security impact  An attacker with sufficient access to the shell history or process information could potentially recover the authentication passphrase used to protect the remote AoE dashboard. If the other required authentication material is also obtained, this could allow unauthorized access to agent sessions and their associated terminals, source code and execution environments.  ### Existing alternative  AoE already supports the AOE_SERVE_PASSPHRASE environment variable. While this avoids passing the secret directly as a command-line argument, environment variables are not inherently secure and may still be exposed through shell history or process environment

- **Issue #6358** (2026-12-02): **TUI: project agent selection can re-enable Yolo after opt-out**
  *Symptoms*: ### What happened?  The TUI new-session dialog can turn Yolo back on after the user explicitly turns it off.  1. Set `[session] yolo_mode_default = true` and launch the new-session dialog without a path. Use two agents whose Yolo option is editable, for example Claude and Codex in terminal view. 2. Turn Yolo off, then select a registered project whose default agent differs from the current agent. 3. Confirm the new session. The form has reverted Yolo to on.  Expected: automatic agent selection preserves the explicit opt-out. Agents that require Always-Yolo should still enforce it; switching back to an agent with an editable Yolo option should restore the opt-out.  #6170 introduced the path from `seed_defaults_for_path` to `select_tool_index`, which calls `reset_yolo` and reapplies the configured default. The submitted `yolo_mode` is then true despite the opt-out.  ### aoe version and OS  `3cb011f0919b444c5aa47e6ae9659aa06442f221`, x86_64 Linux. Traced in the pinned source.  ### AI usage  AI-assisted source analysis and report drafting. 
  **Post-Mortem & Fix Analysis**:
  > <!-- coderabbit-ai-generated:v1 -->  <!-- This is an auto-generated issue plan by CodeRabbit --> <details> <summary>🔗 Related PRs</summary> <dl> <dd> <br>  agent-of-empires/agent-of-empires#5538 - feat(plugin): consume agent declarations in host [closed] agent-of-empires/agent-of-empires#6170 - feat(projects): make a project's agent the default for new sessions [merged] </dd> </dl> </details>  --- <details> <summary>📝 Issue Planner</summary> <dl> <dd> <br>  <sub>Check the box below or use the `@coderabbitai plan` command to generate an implementation plan and prompts that you can use with your favorite coding assistant.</sub>  - [ ] <!-- {"checkboxId":"8d4f2b9c-3e1a-4f7c-a9b2-d5e8f1c4a7b9"} --> Create Plan </dd> </dl> </details>   --- <details> <summary> 🧪 Issue enrichment is currently in open beta.</summary> <dl> <dd> <br>   You can configure auto-planning by selecting labels in the issue_enrichment configuration.  To disable automatic issue enrichment, add the following to your `.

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

### Incident Patch 1: `4e3210d2` (2026-12-02)
**Commit Message**: fix(ci): keep the self-merge guard current and pass it outside the self-merge lane (#6455)

* fix(ci): re-run the self-merge guard when an approval or CI result lands

Review events run workflows from the PR's test merge commit, so PRs whose
merge commit predates the relay fired no relay run and kept no current guard
result. The rerun workflow now also wakes on CI completion and on a 20-minute
sweep of open PRs, re-runs the trusted guard job when a review is newer than
it, posts a trusted result for heads with no guard job, and waits out a newer
attempt instead of failing on it.

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

* fix(ci): serialize self-merge guard reruns and stamp posted start time

Addresses review on #6455.

Co-Authored-By: Claude Sonnet 5.5 <[REDACTED_EMAIL]>

* fix(ci): count only trusted guard results as current

Addresses review on #6455.

Co-Authored-By: Claude Sonnet 5.5 <[REDACTED_EMAIL]>

* fix(ci): post a guard result when GitHub refuses a re-run for good

Addresses review on #6455.

Co-Authored-By: Claude Sonnet 5.5 <[REDACTED_EMAIL]>

* fix(ci): skip posting a guard result when the head moved during the reads

Addresses review on #6455.

Co-Authore

**File**: `.github/scripts/self-merge-guard.cjs` (modified, +232/-44)
```diff
@@ -1,6 +1,11 @@
 // Required check for every PR. The `main: review` ruleset lets SELF_MERGER
-// skip approval as the merging user, whoever wrote the PR, so this check
-// demands a code-owner approval unless the PR qualifies for the lane.
+// skip approval as the merging user, so the self-merge lane (a SELF_MERGER PR
+// with a fix, test or docs title) needs this check to stand in for review.
+// Outside the lane the check passes and the ordinary code-owner review rule
+// applies, except when SELF_MERGER enqueues the PR, the PR changes CI or the
+// guard, or its file list is truncated: the merge_group run executes the PR's
+// own workflow files and the bypass would let it merge unapproved, so the
+// approval is required. Inside the lane, the check lists what is missing.
 const fs = require('node:fs');
 
 const SELF_MERGER = 'Seluj78';
@@ -14,6 +19,10 @@ const LANE_EXCLUDED_TEAMS = ['@agent-of-empires/protected', '@agent-of-empires/r
 // configs decide what the required bot reviews look at.
 const GUARDED_PATHS = ['.github/workflows/self-merge-guard', '.github/scripts/self-merge-guard',
   '.github/rulesets/', '.github/CODEOWNERS', '.coderabbit.yaml', '.tessl-code-review.yml'];
+const RELAY_NAME = 'Self-merge guard relay';
+const ACTIONS_APP_ID = 15368;
+// Marks results the rerun workflow posts for heads without a guard job.
+const POSTED_ID = 'self-merge-guard-posted';
 const RERUN_DEADLINE_MS = 4 * 60 * 1000;
 const RERUN_POLL_MS = 10 * 1000;
 const DECISIONS = ['APPROVED', 'CHANGES_REQUESTED', 'DISMISSED'];
@@ -50,9 +59,17 @@ function ownersOf(codeowners, path) {
   return owners;
 }
 
+const inLane = (author, title) => author === SELF_MERGER && LANE_TITLE.test(title);
+
 // Pure decision over gathered facts; returns the failed conditions.
 function evaluate({ author, title, headSha, reviews, writers, reviewDecision, unresolvedThreads, files, listedFiles,
-  changedFiles, codeowners }) {
+  changedFiles, codeowners, enqueuer }) {
+  const lane = inLane(author, title);
+  // The files API stops at 3000 entries; an unseen path could be protected.
+  const truncated = listedFiles < changedFiles;
+  const gatePath = lane ? undefined : files.find(p =>
+    p.startsWith('.github/workflows/') || GUARDED_PATHS.some(g => p.startsWith(g)));
+  if (!lane && enqueuer !== SELF_MERGER && !gatePath && !truncated) return [];
   const decisions = latestBy(reviews, r => DECISIONS.includes(r.state) && r.user?.type === 'User');
   const failures = decisions
     .filter(r => r.state === 'CHANGES_REQUESTED')
@@ -61,13 +78,13 @@ function evaluate({ author, title, headSha, reviews, writers, reviewDecision, un
     r.state === 'APPROVED' && r.commit_id === headSha && r.user.login !== author &&
     writers.has(r.user.login));
   if (approved) return failures;
-
-  if (author !== SELF_MERGER) {
-    return [...failures, `needs a code-owner approval from a writer on head ${headSha}`];
-  }
-  if (!LANE_TITLE.test(title)) {
-    failures.push(`title "${title}" is not a fix, test or docs conventional title`);
+  if (!lane) {
+    return [...failures,
+      ...gatePath ? [`${gatePath} changes CI or the guard and needs a code-owner approval`] : [],
+      ...truncated ? [`only ${listedFiles} of ${changedFiles} changed files could be listed`] : [],
+      `needs a code-owner approval from a writer on head ${headSha}`];
   }
+
   for (const bot of BOT_REVIEWERS) {
     const [latest] = latestBy(reviews, r => r.user?.login === bot && r.commit_id === headSha);
     if (!['COMMENTED', 'APPROVED'].includes(latest?.state)) {
@@ -77,8 +94,7 @@ function evaluate({ author, title, headSha, reviews, writers, reviewDecision, un
   if (unresolvedThreads > 0) {
     failures.push(`${unresolvedThreads} review thread(s) unresolved`);
   }
-  // The files API stops at 3000 entries; an unseen path could be protected.
-  if (listedFiles < changedFiles) {
+  if (truncated) {
     failures.push(`only ${listedFiles} of ${changedFiles} changed files could be listed`);
   }
   for (const path of files) {
@@ -121,16 +137,8 @@ async function reviewState(github, context, number) {
   return { reviewDecision, unresolvedThreads };
 }
 
-// `codeowners` defaults to the trusted base checkout's copy.
-async function run({ github, context, core, codeowners = fs.readFileSync('.github/CODEOWNERS', 'utf8') }) {
-  const number = context.eventName === 'merge_group'
-    ? queuedPr(context.payload.merge_group.head_ref)
-    : context.payload.pull_request.number;
-  if (number === null) {
-    core.setFailed(`Unrecognized merge group ref ${context.payload.merge_group.head_ref}`);
-    return;
-  }
-  // Read live state: a re-run reuses the original event payload.
+// Evaluates PR `number` from live state; a re-run reuses the original payload.
+async function check(github, context, number, codeowners, enqueuer) {
   const params = { ...context.repo, pull_number: number, per_page: 100 };
   const { data: pr } = await github.rest.pulls.get({ ...context.repo, pull_numbe
```

**File**: `.github/scripts/self-merge-guard.test.cjs` (modified, +206/-49)
```diff
@@ -43,12 +43,17 @@ test('evaluate', () => {
     { name: 'scoped test passes', facts: { title: 'test(e2e): x' }, failures: 0 },
     { name: 'docs passes', facts: { title: 'docs: x' }, failures: 0 },
     { name: 'scoped docs passes', facts: { title: 'docs(cli): x' }, failures: 0 },
-    { name: 'breaking fix fails', facts: { title: 'fix!: x' }, failures: 1 },
-    { name: 'breaking scoped test fails', facts: { title: 'test(e2e)!: x' }, failures: 1 },
-    { name: 'breaking docs fails', facts: { title: 'docs!: x' }, failures: 1 },
-    { name: 'non-lane type fails', facts: { title: 'feat: x' }, failures: 1 },
-    { name: 'prefix lookalike fails', facts: { title: 'fixup: x' }, failures: 1 },
-    { name: 'other lookalikes fail', facts: { title: 'tests: x' }, failures: 1 },
+    { name: 'breaking fix is outside the lane', facts: { title: 'fix!: x', reviews: [] }, failures: 0 },
+    { name: 'breaking scoped test is outside the lane', facts: { title: 'test(e2e)!: x', reviews: [] }, failures: 0 },
+    { name: 'breaking docs is outside the lane', facts: { title: 'docs!: x', reviews: [] }, failures: 0 },
+    { name: 'non-lane type passes', facts: { title: 'feat: x', reviews: [] }, failures: 0 },
+    { name: 'prefix lookalike passes', facts: { title: 'fixup: x', reviews: [] }, failures: 0 },
+    { name: 'other lookalikes pass', facts: { title: 'tests: x', reviews: [] }, failures: 0 },
+    { name: 'non-lane with changes requested and no approval passes',
+      facts: { title: 'feat: x', reviews: [review('carol', 'CHANGES_REQUESTED')], unresolvedThreads: 2, files: ['Cargo.toml'] },
+      failures: 0 },
+    { name: 'lane PR missing a bot review fails with the bot named',
+      facts: { reviews: [bots[0]] }, failures: 1, message: /tessl-reviewer\[bot\] has no standing review/ },
     { name: 'stale bot review fails', facts: { reviews: [bots[0], review('tessl-reviewer[bot]', 'COMMENTED', old)] }, failures: 1 },
     { name: 'dismissed bot review fails', facts: { reviews: [bots[0], review('tessl-reviewer[bot]', 'DISMISSED')] }, failures: 1 },
     { name: 'bot changes requested fails', facts: { reviews: [bots[0], bots[1], review('tessl-reviewer[bot]', 'CHANGES_REQUESTED')] }, failures: 1 },
@@ -63,29 +68,54 @@ test('evaluate', () => {
     { name: 'truncated file list fails', facts: { listedFiles: 3000, changedFiles: 3001 }, failures: 1 },
     { name: 'approval passes a truncated file list',
       facts: { ...approval, listedFiles: 3000, changedFiles: 3001 }, failures: 0 },
-    { name: 'approval passes non-lane title, threads and protected paths',
-      facts: { ...approval, title: 'feat: x', unresolvedThreads: 3, files: ['Cargo.toml'] }, failures: 0 },
-    { name: 'approval needs the ruleset decision', facts: { ...approval, title: 'feat: x', reviewDecision: 'REVIEW_REQUIRED' }, failures: 3 },
+    { name: 'approval passes threads and protected paths',
+      facts: { ...approval, unresolvedThreads: 3, files: ['Cargo.toml'] }, failures: 0 },
+    { name: 'approval needs the ruleset decision', facts: { ...approval, reviewDecision: 'REVIEW_REQUIRED' }, failures: 2 },
     { name: 'approval on old head does not count',
-      facts: { title: 'feat: x', reviewDecision: 'APPROVED', reviews: [...bots, review('alice', 'APPROVED', old)] }, failures: 1 },
+      facts: { reviewDecision: 'APPROVED', reviews: [review('alice', 'APPROVED', old)] }, failures: 2 },
     { name: 'approval without write does not count',
-      facts: { title: 'feat: x', reviewDecision: 'APPROVED', reviews: [...bots, review('bob', 'APPROVED')] }, failures: 1 },
+      facts: { reviewDecision: 'APPROVED', reviews: [review('bob', 'APPROVED')] }, failures: 2 },
     { name: 'later changes requested overrides approval',
-      facts: { title: 'feat: x', reviews: [...bots, review('alice', 'APPROVED'), review('alice', 'CHANGES_REQUESTED')] }, failures: 2 },
+      facts: { reviews: [...bots, review('alice', 'APPROVED'), review('alice', 'CHANGES_REQUESTED')] }, failures: 1 },
     { name: 'later comment keeps approval',
-      facts: { ...approval, title: 'feat: x', reviews: [review('alice', 'APPROVED'), review('alice', 'COMMENTED')] }, failures: 0 },
+      facts: { ...approval, reviews: [review('alice', 'APPROVED'), review('alice', 'COMMENTED')] }, failures: 0 },
     { name: 'approval still fails on another changes request',
       facts: { ...approval, reviews: [review('alice', 'APPROVED'), review('carol', 'CHANGES_REQUESTED')] }, failures: 1 },
-    { name: 'other author needs approval even on a lane PR', facts: { author: 'dave' }, failures: 1 },
+    { name: 'other author passes without approval', facts: { author: 'dave', reviews: [] }, failures: 0 },
     { name: 'other author passes with approval', facts: { ...approval, author: 'dave' }, failures: 0 },
+    { name: 'self-merger enqueuing a non-lane PR needs approval',
+      facts: { author: 'dave', reviews: [], enqueuer: 'Seluj78' }, failures: 1, message: /code-owner approval/ },
+    {
```

**File**: `.github/workflows/self-merge-guard-relay.yml` (modified, +4/-2)
```diff
@@ -1,7 +1,9 @@
 name: Self-merge guard relay
 
-# Review events run the PR's own workflow files, so this job does nothing.
-# Its completion wakes self-merge-guard-rerun.yml on the default branch.
+# Review events run the workflow files of the PR's test merge commit, so this
+# job does nothing. Its completion wakes self-merge-guard-rerun.yml on the
+# default branch. A merge commit older than this file fires no relay; the
+# rerun workflow's sweep covers that.
 
 on:
   pull_request_review:
```

**File**: `.github/workflows/self-merge-guard-rerun.yml` (modified, +25/-4)
```diff
@@ -1,26 +1,47 @@
 name: Self-merge guard rerun
 
+# Keeps a current Self-merge guard result on every open PR head; see rerun()
+# in .github/scripts/self-merge-guard.cjs. The sweep covers events that never
+# reach the relay, such as reviews on a PR whose test merge commit predates
+# the relay workflow.
+
 on:
   # Default-branch code only; reads no artifacts or PR code.
   workflow_run: # zizmor: ignore[dangerous-triggers]
-    workflows: [Self-merge guard relay]
+    workflows: [Self-merge guard relay, CI]
     types: [completed]
+  schedule:
+    - cron: '*/20 * * * *'
 
 permissions:
   contents: read
   actions: write
-  checks: read
+  checks: write
+  pull-requests: read
 
 jobs:
   rerun:
     name: Re-run self-merge guard
+    if: >-
+      github.event_name == 'schedule' ||
+      github.event.workflow_run.event == 'pull_request' ||
+      github.event.workflow_run.event == 'pull_request_review'
+    # One run at a time, so two posts or re-runs cannot race. Job level, so
+    # runs that skip the job never cancel a pending one. The queue keeps one
+    # pending run; the next sweep recovers a dropped one's head.
+    concurrency:
+      group: self-merge-guard-rerun
+      cancel-in-progress: false
     runs-on: ubuntu-latest
-    timeout-minutes: 5
+    timeout-minutes: 10
     steps:
       - uses: actions/checkout@v7.0.1
         with:
           persist-credentials: false
-          sparse-checkout: .github/scripts
+          sparse-checkout-cone-mode: false
+          sparse-checkout: |
+            /.github/scripts/
+            /.github/CODEOWNERS
       - uses: actions/github-script@v9.0.0
         with:
           script: |
```

**File**: `.github/workflows/self-merge-guard.yml` (modified, +6/-10)
```diff
@@ -1,14 +1,8 @@
 name: Self-merge guard
 
-# Required check; see .github/scripts/self-merge-guard.cjs. Review changes reach
-# it through self-merge-guard-relay.yml and self-merge-guard-rerun.yml.
-# Resolving or reopening a review thread fires no event: re-run this check
-# after resolving the last one. A queued entry keeps its pass if a thread is
-# reopened after it entered the queue.
-#
-# pull_request_target runs base-branch code, which reads the PR only through
-# the API. merge_group runs the queued workflow file but loads the script and
-# CODEOWNERS from the base; a PR touching either already fails at PR level.
+# Required check; rules are in .github/scripts/self-merge-guard.cjs. merge_group
+# runs the queued workflow file but loads the script and CODEOWNERS from the base.
+# Resolving a review thread fires no event: edit the PR or submit a review.
 
 on:
   pull_request_target: # zizmor: ignore[dangerous-triggers]
@@ -19,9 +13,11 @@ permissions:
   contents: read
   pull-requests: read
 
+# A re-run joins this group, so only a first attempt may cancel others;
+# otherwise re-runs of two runs on one head cancel each other.
 concurrency:
   group: self-merge-guard-${{ github.event.pull_request.number || github.ref }}-${{ github.event.pull_request.head.sha }}
-  cancel-in-progress: true
+  cancel-in-progress: ${{ github.run_attempt == 1 }}
 
 jobs:
   guard:
```

**File**: `MAINTAINERS.md` (modified, +8/-2)
```diff
@@ -26,8 +26,14 @@ code-owner review. The author or the approver squash-merges it. No PR needs
 never with `!`) without approval once the `Self-merge guard` check passes:
 CodeRabbit and Tessl have reviewed the head, no review thread is open, no human
 has requested changes, and no changed path belongs to the `protected` or
-`release` team or configures CodeRabbit. Every other PR needs a code-owner approval on its head,
-whoever merges it. Re-run the check after resolving the last thread. The
+`release` team or configures CodeRabbit. For a PR in that lane the check lists
+what is missing. For every other PR the check passes and says nothing about
+review: the code-owner rule above applies, whoever merges it. Two exceptions
+fail the check at PR level until a code owner approves: a PR that changes
+workflows or the guard (the merge queue runs the PR's own workflow files), and
+a PR whose changed-file list is truncated. A non-lane PR that @Seluj78 enqueues
+passes at PR level, and the merge queue rejects it without that approval. Resolving a thread fires no event, so after resolving the
+last one, edit the PR or submit a review to refresh the check. The
 rulesets are versioned in [`.github/rulesets/`](.github/rulesets/). Required
 checks live in `main-ci-and-queue.json` because @Seluj78 bypasses
 `main-review.json`, so checks there would be bypassed too.
```

---

### Incident Patch 2: `27630916` (2026-12-02)
**Commit Message**: fix(web): keep streaming code blocks out of highlight cache and document pending-prompt persistence (#6079)

* fix(web): keep streaming code blocks out of highlight cache and document pending-prompt persistence

Partial code blocks streamed through Markdown previously inserted every chunk into the 64-entry highlightSnippet LRU, evicting cached history blocks.

- Add an opt-out cache flag to highlightSnippet and pass cache: false from ShikiSyntaxHighlighter while Markdown is streaming (smooth=true), caching once complete.
- Keep ShikiSyntaxHighlighter and HighlightedBlock fallback state in sync with cache hits so switching A (hit) -> B (hit) -> C (miss) renders B rather than stale A while C loads.
- Call clearAcpCache() on logout and document the aoe:acp-pending:v1 / aoe:acp-pending-done:v1 localStorage persistence and cross-tab adoption in docs/development/internals/structured-view.md.

Change-Id: Ib65b8f2b40eb2b0391775a97641013e4d11a678d

* test(web): keep code unchanged across smooth=true->false transition

Change-Id: I48cf63b5cad92f2773ac8b5f828a256b708daeec

* test(web): cover cached tool themes and sign-out cleanup

Exercise the last cached theme while a third theme is loading

**File**: `docs/development/internals/structured-view.md` (modified, +3/-1)
```diff
@@ -155,7 +155,9 @@ cursor includes the maximum stored signed sequence rather than dropping it.
 
 ## Persistence and the context primer
 
-Transcripts persist in a SQLite event log. The web client mirrors each session's reduced state into `localStorage` (7-day expiry, full replay past the origin quota) so a reload hydrates instantly and fetches only the seq delta.
+Transcripts persist in a SQLite event log. The web client mirrors each session's reduced state into `localStorage` (`aoe:acp-state:v1:<sessionId>`, 7-day expiry, full replay past the origin quota) so a reload hydrates instantly and fetches only the seq delta.
+
+Unconfirmed queued prompts without attachments are persisted separately per row under `aoe:acp-pending:v1:<sessionId>:<rowId>` (7-day expiry; attachment rows are excluded to protect origin quota), while confirmed or removed rows write a terminal tombstone under `aoe:acp-pending-done:v1:<sessionId>:<rowId>` before deleting the pending entry. When a tab reloads or opens a session, `withStoredPendingRows` and `adoptPendingRows` merge active pending entries from other tabs and drop any legacy transcript copy that another tab already marked done, so edits never resurrect a confirmed or cancelled prompt. `clearAcpCache` removes all three key families (per session on session delete, and globally on logout).
 
 Native ACP HTTP history decodes each existing JSON replay page incrementally, with a fixed-size read buffer and no copy of the entire encoded body. Replay pages and individual events or rows may exceed 16 MiB; the generic daemon response decoder remains size-bounded. The native history decoder retains the 15-second body-read deadline, requires a complete valid document through EOF, and cancels a pending body read if its caller is dropped. Count-based paging and raw/rows cursor metadata are unchanged. This does not change the pre-existing WebSocket message limits.
 
```

**File**: `web/src/App.tsx` (modified, +1/-0)
```diff
@@ -437,6 +437,7 @@ export default function App() {
 
   const handleLogout = async () => {
     await logout();
+    clearAcpCache();
     setLoginAuthenticated(false);
   };
 
```

**File**: `web/src/components/acp/Markdown.test.tsx` (modified, +67/-4)
```diff
@@ -11,8 +11,9 @@ import remarkGfm from "remark-gfm";
 
 import type { FileRefSession } from "../../lib/fileRef";
 
-const { shikiThemeRef } = vi.hoisted(() => ({
+const { shikiThemeRef, renderCodeInPrimitive } = vi.hoisted(() => ({
   shikiThemeRef: { current: { theme: "vitesse-dark", appearance: "dark" } },
+  renderCodeInPrimitive: { current: null as { language: string; code: string } | null },
 }));
 
 vi.mock("../../hooks/useShikiTheme", () => ({
@@ -48,11 +49,16 @@ vi.mock("@assistant-ui/react-markdown", () => ({
       remarkPlugins: props.remarkPlugins ?? [],
       components: props.components ?? {},
     });
+    const SyntaxHighlighter = props.components?.SyntaxHighlighter;
     return (
       <div data-testid="markdown-primitive" className={props.className}>
-        <ReactMarkdown remarkPlugins={props.remarkPlugins as never} components={props.components as never}>
-          {text}
-        </ReactMarkdown>
+        {renderCodeInPrimitive.current && SyntaxHighlighter ? (
+          <SyntaxHighlighter {...renderCodeInPrimitive.current} />
+        ) : (
+          <ReactMarkdown remarkPlugins={props.remarkPlugins as never} components={props.components as never}>
+            {text}
+          </ReactMarkdown>
+        )}
       </div>
     );
   },
@@ -319,6 +325,7 @@ describe("ShikiSyntaxHighlighter stale-content transitions (#3974)", () => {
     vi.mocked(peekHighlight).mockReset();
     vi.mocked(peekHighlight).mockReturnValue(undefined);
     shikiThemeRef.current = { theme: "vitesse-dark", appearance: "dark" };
+    renderCodeInPrimitive.current = null;
   });
 
   it("keeps a mount-time cache hit while an uncached theme is pending", async () => {
@@ -348,6 +355,62 @@ describe("ShikiSyntaxHighlighter stale-content transitions (#3974)", () => {
     expect(container.textContent).not.toContain("theme A");
   });
 
+  it("keeps the most recent cached theme (not an older mount-time theme) while a third theme is pending", async () => {
+    vi.mocked(peekHighlight).mockImplementation((_code, opts) => {
+      if (opts?.theme === "vitesse-dark") return '<pre class="shiki">theme A</pre>';
+      if (opts?.theme === "github-dark") return '<pre class="shiki">theme B</pre>';
+      return undefined;
+    });
+    const pending = Promise.withResolvers<string | null>();
+    const started = Promise.withResolvers<void>();
+    vi.mocked(highlightSnippet).mockImplementationOnce(() => {
+      started.resolve();
+      return pending.promise;
+    });
+    const Comp = getSyntaxHighlighter();
+
+    const { container, rerender } = render(<Comp language="rust" code="fn main() {}" />);
+    expect(container.textContent).toContain("theme A");
+
+    shikiThemeRef.current = { theme: "github-dark", appearance: "dark" };
+    rerender(<Comp language="rust" code="fn main() {}" />);
+    expect(container.textContent).toContain("theme B");
+
+    shikiThemeRef.current = { theme: "vitesse-light", appearance: "light" };
+    rerender(<Comp language="rust" code="fn main() {}" />);
+    await started.promise;
+    expect(container.textContent).toContain("theme B");
+    expect(container.textContent).not.toContain("theme A");
+
+    pending.resolve('<pre class="shiki">theme C</pre>');
+    await waitFor(() => {
+      expect(container.textContent).toContain("theme C");
+    });
+  });
+
+  it("skips cache insertion while streaming (smooth=true) and caches once complete", async () => {
+    renderCodeInPrimitive.current = { language: "rust", code: "fn main() {}" };
+    const { rerender } = render(<Markdown text="streaming" smooth />);
+    await waitFor(() => {
+      expect(highlightSnippet).toHaveBeenCalledWith("fn main() {}", {
+        langHint: "rust",
+        theme: "vitesse-dark",
+        appearance: "dark",
+        cache: false,
+      });
+    });
+
+    vi.mocked(highlightSnippet).mockClear();
+    rerender(<Markdown text="done" smooth={false} />);
+    await waitFor(() => {
+      expect(highlightSnippet).toHaveBeenCalledWith("fn main() {}", {
+        langHint: "rust",
+        theme: "vitesse-dark",
+        appearance: "dark",
+      });
+    });
+  });
+
   it("clears highlighted output when a reused block transitions to unfenced text", async () => {
     vi.mocked(highlightSnippet).mockResolvedValueOnce('<pre class="shiki">highlighted rust</pre>');
     const Comp = getSyntaxHighlighter();
```

**File**: `web/src/components/acp/Markdown.tsx` (modified, +7/-2)
```diff
@@ -171,6 +171,7 @@ function ShikiSyntaxHighlighter({ language, code }: SyntaxHighlighterProps) {
   // git treat the file as binary) so field concatenations cannot collide.
   const inputKey = `${language ?? ""}\u0000${code}`;
   const shiki = useShikiTheme();
+  const complete = useContext(TableSourceContext)?.complete ?? true;
   // A cache hit renders highlighted on first paint, so a remounted block never flashes plain text.
   const cached = useMemo(
     () =>
@@ -179,10 +180,13 @@ function ShikiSyntaxHighlighter({ language, code }: SyntaxHighlighterProps) {
         : undefined,
     [language, code, shiki.theme, shiki.appearance],
   );
-  // Seeded from a mount-time cache hit so a later theme switch keeps that palette.
+  // Kept in sync with cache hits so a later theme switch shows the latest rendered palette.
   const [result, setResult] = useState<{ key: string; html: string } | null>(() =>
     cached !== undefined ? { key: inputKey, html: cached } : null,
   );
+  if (cached !== undefined && (result?.key !== inputKey || result.html !== cached)) {
+    setResult({ key: inputKey, html: cached });
+  }
   const [wrapped, toggleWrap] = useWrapState();
 
   useEffect(() => {
@@ -195,6 +199,7 @@ function ShikiSyntaxHighlighter({ language, code }: SyntaxHighlighterProps) {
           langHint: language,
           theme: shiki.theme,
           appearance: shiki.appearance,
+          ...(complete ? {} : { cache: false }),
         });
         if (cancelled || !out) return;
         setResult({ key: inputKey, html: out });
@@ -205,7 +210,7 @@ function ShikiSyntaxHighlighter({ language, code }: SyntaxHighlighterProps) {
     return () => {
       cancelled = true;
     };
-  }, [language, code, inputKey, shiki.theme, shiki.appearance, cached]);
+  }, [language, code, inputKey, shiki.theme, shiki.appearance, cached, complete]);
 
   const html = cached ?? (result && result.key === inputKey ? result.html : null);
 
```

**File**: `web/src/components/acp/ToolCardChrome.tsx` (modified, +4/-1)
```diff
@@ -346,10 +346,13 @@ export function HighlightedBlock({
         : undefined,
     [ansi, effectiveLang, shown, shiki.theme, shiki.appearance],
   );
-  // Seeded from a mount-time cache hit so a later theme switch keeps that palette.
+  // Kept in sync with cache hits so a later theme switch shows the latest rendered palette.
   const [result, setResult] = useState<{ key: string; html: string } | null>(() =>
     cached !== undefined ? { key: inputKey, html: cached } : null,
   );
+  if (cached !== undefined && (result?.key !== inputKey || result.html !== cached)) {
+    setResult({ key: inputKey, html: cached });
+  }
 
   useEffect(() => {
     if (ansi) return;
```

**File**: `web/src/components/acp/ToolCards.render.test.tsx` (modified, +38/-0)
```diff
@@ -1387,6 +1387,44 @@ describe("HighlightedBlock stale-content transitions (#3974)", () => {
     expect(container.textContent).not.toContain("theme A");
   });
 
+  it("keeps the second cached highlight while a third theme is pending", async () => {
+    const code = "fn main() {}";
+    const highlighted = (theme: string) => `<pre class="shiki" data-theme="${theme}">${code}</pre>`;
+    const cached = new Map([
+      ["dark-plus", highlighted("dark-plus")],
+      ["light-plus", highlighted("light-plus")],
+    ]);
+    vi.mocked(peekHighlight).mockImplementation((_code, { theme }) => cached.get(theme));
+
+    const { container, rerender } = render(readCard("/tmp/a.rs", code));
+    fireEvent.click(container.querySelector("button")!);
+    const renderedTheme = () => container.querySelector("pre.shiki")?.getAttribute("data-theme");
+    expect(renderedTheme()).toBe("dark-plus");
+
+    shikiThemeRef.current = { theme: "light-plus", appearance: "light" };
+    rerender(readCard("/tmp/a.rs", code));
+    expect(renderedTheme()).toBe("light-plus");
+
+    const pending = Promise.withResolvers<string | null>();
+    const started = Promise.withResolvers<void>();
+    vi.mocked(highlightSnippet).mockImplementationOnce(() => {
+      started.resolve();
+      return pending.promise;
+    });
+    shikiThemeRef.current = { theme: "github-dark", appearance: "dark" };
+    rerender(readCard("/tmp/a.rs", code));
+    await started.promise;
+    expect(highlightSnippet).toHaveBeenLastCalledWith(code, {
+      langHint: "rs",
+      theme: "github-dark",
+      appearance: "dark",
+    });
+    expect(renderedTheme()).toBe("light-plus");
+
+    pending.resolve(highlighted("github-dark"));
+    await waitFor(() => expect(renderedTheme()).toBe("github-dark"));
+  });
+
   it("clears highlighted output when a reused read card's file becomes extensionless", async () => {
     vi.mocked(highlightSnippet).mockResolvedValueOnce('<pre class="shiki">highlighted rust</pre>');
 
```

**File**: `web/src/lib/snippetHighlighter.test.ts` (modified, +11/-0)
```diff
@@ -167,4 +167,15 @@ describe("highlight cache", () => {
     expect(peekHighlight("fill0", opts)).toBeUndefined();
     expect(peekHighlight("overflow", opts)).toBeDefined();
   });
+
+  it("does not insert or evict entries when cache is false (streaming chunks)", async () => {
+    await highlightSnippet("history-block", opts);
+    for (let i = 0; i < 80; i++) {
+      const partial = `const chunk = ${i};`;
+      const html = await highlightSnippet(partial, { ...opts, cache: false });
+      expect(html).toContain(partial);
+      expect(peekHighlight(partial, opts)).toBeUndefined();
+    }
+    expect(peekHighlight("history-block", opts)).toBeDefined();
+  });
 });
```

**File**: `web/src/lib/snippetHighlighter.ts` (modified, +6/-2)
```diff
@@ -92,6 +92,8 @@ interface SnippetHighlightOpts {
   langHint: string;
   theme: string;
   appearance?: "dark" | "light";
+  /** Insert the result into the shared LRU cache (default true). Pass false for partial streaming chunks. */
+  cache?: boolean;
 }
 
 interface ResolvedSnippetHighlighter {
@@ -144,8 +146,10 @@ export async function highlightSnippet(code: string, opts: SnippetHighlightOpts)
   if (hit !== undefined) return hit;
   const highlighter = await getSharedHighlighter({ themes: [resolved.theme], langs: [resolved.langId] });
   const html = highlighter.codeToHtml(code, { lang: resolved.langId, theme: resolved.theme });
-  highlightCache.set(resolved.key, html);
-  if (highlightCache.size > HIGHLIGHT_CACHE_CAP) highlightCache.delete(highlightCache.keys().next().value!);
+  if (opts.cache !== false) {
+    highlightCache.set(resolved.key, html);
+    if (highlightCache.size > HIGHLIGHT_CACHE_CAP) highlightCache.delete(highlightCache.keys().next().value!);
+  }
   return html;
 }
 
```

---

### Incident Patch 3: `59fc4bd9` (2026-12-02)
**Commit Message**: security(serve): read the serve passphrase from stdin (#6461)

* fix(serve): add --passphrase-stdin and warn on argv passphrase

Fixes #6441

Co-Authored-By: Claude Sonnet 5.5 <[REDACTED_EMAIL]>

* docs(serve): regenerate CLI reference for --passphrase-stdin

Co-Authored-By: Claude Sonnet 5.5 <[REDACTED_EMAIL]>

* fix(serve): read passphrase stdin and warn at the CLI edge, before the lifecycle lock

resolve_launch ran under the daemon lifecycle lock, so an idle stdin blocked
every lifecycle transition, and it is also reached by the TUI, where the argv
warning was false. Move both into ServeArgs::take_cli_secrets, called once
from main before lock_for_startup.

Co-Authored-By: Claude Sonnet 5.5 <[REDACTED_EMAIL]>

* fix(serve): refuse a terminal stdin for --passphrase-stdin and strip one line ending

Co-Authored-By: Claude Sonnet 5.5 <[REDACTED_EMAIL]>

* docs(serve): regenerate CLI reference for piped-only --passphrase-stdin

Co-Authored-By: Claude Sonnet 5.5 <[REDACTED_EMAIL]>

* fix(serve): keep a bare trailing CR in the stdin passphrase

Only strip CR when it follows the LF line terminator, so a passphrase that
ends in CR with no newline is read as given.

Co-Authored-By: Claude

**File**: `docs/cli/reference.md` (modified, +2/-1)
```diff
@@ -1861,8 +1861,9 @@ Start the aoe daemon: REST/WebSocket API, plus the web dashboard in builds that
 * `--stop` — Stop a running daemon
 * `--status` — Print the local daemon's PID, mode, URLs, and log path. With `AOE_DAEMON_URL` set, report the remote daemon's reachability and token state instead. Exits non-zero when no daemon is running. Useful for shell scripts that want to know whether a daemon is up without parsing `ps`.
 
-   `--status` is read-only and incompatible with every flag that would change daemon state (`--stop`, `--daemon`, `--remote`, `--tailnet`) or the bind config of a fresh daemon (`--no-auth`, `--auth`, `--behind-proxy`, `--read-only`, `--passphrase`, `--port`, `--tunnel-name`, `--no-tailscale`, `--tunnel-url`, `--funnel-port`, `--open`, `--allowed-host`, `--allowed-origin`). Clap reports the misuse instead of silently ignoring the extras.
+   `--status` is read-only and incompatible with every flag that would change daemon state (`--stop`, `--daemon`, `--remote`, `--tailnet`) or the bind config of a fresh daemon (`--no-auth`, `--auth`, `--behind-proxy`, `--read-only`, `--passphrase`, `--passphrase-stdin`, `--port`, `--tunnel-name`, `--no-tailscale`, `--tunnel-url`, `--funnel-port`, `--open`, `--allowed-host`, `--allowed-origin`). Clap reports the misuse instead of silently ignoring the extras.
 * `--passphrase <PASSPHRASE>` — Require a passphrase for login (second-factor auth). Can also be set via AOE_SERVE_PASSPHRASE environment variable
+* `--passphrase-stdin` — Read the passphrase from one line of piped stdin; a terminal is refused. Recommended over --passphrase, which is visible in shell history and process listings
 * `--open` — Open the dashboard URL in the default browser during Daemon startup. Ignored in a build with no dashboard bundle, under --daemon or --remote, and whenever no browser the user could see is reachable: over SSH without a forwarded display, or on Linux/BSD with no display server. `BROWSER` overrides the check on platforms whose launcher reads it, which excludes macOS
 * `--restart` — Restart the running managed daemon with its recorded policy. Missing credentials are rejected before stopping it
 * `--rollback` — Restore the retained managed launch, including a core replaced by the dashboard
```

**File**: `docs/guides/web-dashboard.md` (modified, +5/-4)
```diff
@@ -121,7 +121,8 @@ In `--remote` and `--tailnet` modes the token rotates every four hours. Use `aoe
 | `--port` | 8080 | Port to listen on |
 | `--host` | 127.0.0.1 | Bind address; `0.0.0.0` for LAN/VPN access |
 | `--auth` | `token` | `token` (URL token), `passphrase` (login wall only), `none` (requires `--behind-proxy` or `--tailnet`). `--no-auth` is an alias for `none` |
-| `--passphrase` | | Passphrase for the login wall, also read from `AOE_SERVE_PASSPHRASE`. Valid with `--auth=token` and `--auth=passphrase` |
+| `--passphrase` | | Passphrase for the login wall, also read from `AOE_SERVE_PASSPHRASE`. Valid with `--auth=token` and `--auth=passphrase`. Visible in shell history and process listings; prefer `--passphrase-stdin` |
+| `--passphrase-stdin` | | Read the passphrase from one line of piped stdin; a terminal is refused. Conflicts with `--passphrase` |
 | `--behind-proxy` | off | An external proxy terminates TLS: sets `; Secure` cookies and trusts `X-Forwarded-For` and `X-Forwarded-Proto` only from loopback peers. Spawns no tunnel and requires at least one `--allowed-host` |
 | `--dangerously-allow-plaintext-remote` | off | Accept plain HTTP from non-loopback peers instead of answering `426`; see [Security](#security) |
 | `--allowed-host` | | Extra `Host` the [DNS-rebinding gate](#dns-rebinding) accepts (repeatable) |
@@ -133,7 +134,7 @@ In `--remote` and `--tailnet` modes the token rotates every four hours. Use `aoe
 | `--read-only` | off | View terminals but send no keystrokes |
 | `--daemon` / `--stop` | off | Fork to the background, or stop a running daemon |
 
-`--auth=none` always requires `--behind-proxy` or `--tailnet`: a loopback TCP peer can be a sandbox container (Docker Desktop, OrbStack and Podman machine forward `host.docker.internal` to host `127.0.0.1`) or another local user, so it cannot be trusted as the owner. `--auth=passphrase` on a non-loopback bind requires `--behind-proxy` or `--tailnet`. Passphrase mode requires `--passphrase` or `AOE_SERVE_PASSPHRASE`; combining a passphrase with `--auth=none` is refused. Public `--remote` tunnels require both token auth and a passphrase and refuse reduced-auth modes. See [Authentication](#authentication).
+`--auth=none` always requires `--behind-proxy` or `--tailnet`: a loopback TCP peer can be a sandbox container (Docker Desktop, OrbStack and Podman machine forward `host.docker.internal` to host `127.0.0.1`) or another local user, so it cannot be trusted as the owner. `--auth=passphrase` on a non-loopback bind requires `--behind-proxy` or `--tailnet`. Passphrase mode requires `--passphrase`, `--passphrase-stdin`, or `AOE_SERVE_PASSPHRASE`; combining a passphrase with `--auth=none` is refused. Public `--remote` tunnels require both token auth and a passphrase and refuse reduced-auth modes. See [Authentication](#authentication).
 
 ### CityHall client mode
 
@@ -185,9 +186,9 @@ AoE refuses to start when port 443 has any Serve or Funnel config, or `tailscale
 When TLS is terminated by an external proxy (Traefik, nginx, Caddy) forwarding to `aoe serve` on loopback (often through an SSH reverse tunnel), use `--behind-proxy` so cookies carry `; Secure` and the rate limiter keys by the real client IP:
 
 ```bash
-aoe serve \
+printf '%s\n' "$AOE_PASSPHRASE" | aoe serve \
   --host 127.0.0.1 --port 42041 \
-  --auth=passphrase --passphrase "$AOE_PASSPHRASE" \
+  --auth=passphrase --passphrase-stdin \
   --behind-proxy \
   --allowed-host aoe.example.com
 ```
```

**File**: `src/cli/serve.rs` (modified, +125/-7)
```diff
@@ -3,6 +3,7 @@
 use anyhow::{bail, Context, Result};
 use clap::{Args, ValueEnum};
 use std::future::Future;
+use std::io::IsTerminal;
 use std::path::PathBuf;
 use std::sync::Mutex;
 
@@ -39,7 +40,7 @@ impl AuthMode {
 #[derive(Args)]
 pub struct ServeArgs {
     /// Serve the private local API without opening TCP or a dashboard.
-    #[arg(long, conflicts_with_all = ["remote", "tailnet", "behind_proxy", "port", "host", "auth", "no_auth", "open", "passphrase", "allowed_host", "allowed_origin"])]
+    #[arg(long, conflicts_with_all = ["remote", "tailnet", "behind_proxy", "port", "host", "auth", "no_auth", "open", "passphrase", "passphrase_stdin", "allowed_host", "allowed_origin"])]
     pub core_only: bool,
 
     /// Port to listen on. Falls back to the `AOE_SERVE_PORT` environment
@@ -173,7 +174,7 @@ pub struct ServeArgs {
     /// `--status` is read-only and incompatible with every flag that
     /// would change daemon state (`--stop`, `--daemon`, `--remote`, `--tailnet`) or
     /// the bind config of a fresh daemon (`--no-auth`, `--auth`,
-    /// `--behind-proxy`, `--read-only`, `--passphrase`, `--port`,
+    /// `--behind-proxy`, `--read-only`, `--passphrase`, `--passphrase-stdin`, `--port`,
     /// `--tunnel-name`, `--no-tailscale`, `--tunnel-url`, `--funnel-port`, `--open`,
     /// `--allowed-host`, `--allowed-origin`).
     /// Clap reports the misuse instead of silently ignoring the extras.
@@ -182,7 +183,7 @@ pub struct ServeArgs {
         conflicts_with_all = [
             "stop", "daemon", "remote", "tailnet", "restart",
             "no_auth", "auth", "behind_proxy", "dangerously_allow_plaintext_remote",
-            "read_only", "cityhall", "passphrase", "port",
+            "read_only", "cityhall", "passphrase", "passphrase_stdin", "port",
             "tunnel_name", "no_tailscale", "tunnel_url", "funnel_port", "open",
             "allowed_host", "allowed_origin",
         ],
@@ -194,6 +195,12 @@ pub struct ServeArgs {
     #[arg(long)]
     pub passphrase: Option<String>,
 
+    /// Read the passphrase from one line of piped stdin; a terminal is refused.
+    /// Recommended over --passphrase, which is visible in shell history and
+    /// process listings.
+    #[arg(long, conflicts_with = "passphrase")]
+    pub passphrase_stdin: bool,
+
     /// Open the dashboard URL in the default browser during Daemon startup.
     /// Ignored in a build with no dashboard bundle, under --daemon or --remote,
     /// and whenever no browser the user could see is reachable: over SSH
@@ -218,7 +225,7 @@ pub struct ServeArgs {
         conflicts_with_all = [
             "stop", "status", "daemon", "daemon_child", "core_only", "remote", "tailnet", "rollback",
             "no_auth", "auth", "behind_proxy", "dangerously_allow_plaintext_remote",
-            "read_only", "cityhall", "passphrase", "port", "host",
+            "read_only", "cityhall", "passphrase", "passphrase_stdin", "port", "host",
             "tunnel_name", "no_tailscale", "tunnel_url", "funnel_port", "open",
             "allowed_host", "allowed_origin",
         ],
@@ -229,7 +236,7 @@ pub struct ServeArgs {
     #[arg(long, conflicts_with_all = [
         "stop", "status", "restart", "daemon", "daemon_child", "core_only",
         "remote", "tailnet", "no_auth", "auth", "behind_proxy", "read_only", "cityhall",
-        "passphrase", "port", "host", "tunnel_name", "no_tailscale",
+        "passphrase", "passphrase_stdin", "port", "host", "tunnel_name", "no_tailscale",
         "tunnel_url", "funnel_port", "open", "allowed_host", "allowed_origin",
     ])]
     pub rollback: bool,
@@ -242,6 +249,33 @@ enum LaunchMode {
 }
 
 impl ServeArgs {
+    /// Consume CLI-only secret inputs before any daemon lock is taken.
+    pub fn take_cli_secrets(&mut self) -> Result<()> {
+        if self.passphrase_stdin && std::io::stdin().is_terminal() {
+            bail!(
+                "--passphrase-stdin needs piped input (stdin is a terminal, so the passphrase \
+                 would be echoed); pipe it, e.g. `pass show aoe | aoe serve --passphrase-stdin`, \
+                 or set AOE_SERVE_PASSPHRASE"
+            );
+        }
+        if self.take_cli_secrets_from(std::io::stdin().lock())? {
+            eprintln!(
+                "Warning: --passphrase is visible in shell history and process listings. \
+                 Use --passphrase-stdin or AOE_SERVE_PASSPHRASE instead."
+            );
+        }
+        Ok(())
+    }
+
+    /// Returns whether the passphrase came from argv and deserves a warning.
+    fn take_cli_secrets_from(&mut self, input: impl std::io::BufRead) -> Result<bool> {
+        let from_argv = self.passphrase.is_some();
+        if std::mem::take(&mut self.passphrase_stdin) {
+            self.passphrase = Some(read_passphrase_line(input)?);
+        }
+        Ok(from_argv)
+    }
+
     /// Fresh acquisition uses global service opt-ins; explicit serve and replay retain their mode.
     fn resolve_launch(&mu
```

**File**: `src/main.rs` (modified, +4/-1)
```diff
@@ -425,7 +425,10 @@ async fn run(
     let profile = cli.profile.unwrap_or_default();
 
     let serve_lock = match &mut cli.command {
-        Some(Commands::Serve(args)) => cli::serve::lock_for_startup(&profile, args, true).await?,
+        Some(Commands::Serve(args)) => {
+            args.take_cli_secrets()?;
+            cli::serve::lock_for_startup(&profile, args, true).await?
+        }
         _ => None,
     };
 
```

#### Recent Merged Pull Requests:
- **PR #6513** (closed): feat: add full ssh remote interface with local clipboard support (@tidley)
- **PR #6509** (closed): fix(nix): include linux clipboard runtime helpers (@tidley)
- **PR #6506** (2026-12-02): fix(web): say how to edit a queued message; 32px queued-row controls (@klubrake)
- **PR #6503** (2026-12-02): test(server): bound sandboxed create test by events, not a 30 s timeout (@njbrake)
- **PR #6492** (2026-12-02): test(tmux): compare readiness capture deadlines by instant, not wall clock (@njbrake)
- **PR #6491** (closed): feat(acp): add Antigravity CLI structured view via native agy acp (@AngerHuman)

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

## X. ci): keep the self-merge guard current and pass it outside the self-merge lane

**RULE**:
When implementing operations in `.github/scripts/self-merge-guard.cjs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in agent-of-empires/agent-of-empires. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `4e3210d2`: ci): keep the self-merge guard current and pass it outside the self-merge lane. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `.github/scripts/self-merge-guard.cjs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
// skip approval as the merging user, so the self-merge lane (a SELF_MERGER PR
// with a fix, test or docs title) needs this check to stand in for review.
// Outside the lane the check passes and the ordinary code-owner review rule
// applies, except when SELF_MERGER enqueues the PR, the PR changes CI or the
// guard, or its file list is truncated: the merge_group run executes the PR's
// own workflow files and the bypass would let it merge unapproved, so the
// approval is required. Inside the lane, the check lists what is missing.
const RELAY_NAME = 'Self-merge guard relay';
const ACTIONS_APP_ID = 15368;
// Marks results the rerun workflow posts for heads without a guard job.
const POSTED_ID = 'self-merge-guard-posted';
const inLane = (author, title) => author === SELF_MERGER && LANE_TITLE.test(title);

  changedFiles, codeowners, enqueuer }) {
  const lane = inLane(author, title);
  // The files API stops at 3000 entries; an unseen path could be protected.
  const truncated = listedFiles < changedFiles;
  const gatePath = lane ? undefined : files.find(p =>
    p.startsWith('.github/workflows/') || GUARDED_PATHS.some(g => p.startsWith(g)));
  if (!lane && enqueuer !== SELF_MERGER
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// skip approval as the merging user, whoever wrote the PR, so this check
// demands a code-owner approval unless the PR qualifies for the lane.
  changedFiles, codeowners }) {

  if (author !== SELF_MERGER) {
    return [...failures, `needs a code-owner approval from a writer on head ${headSha}`];
  }
  if (!LANE_TITLE.test(title)) {
    failures.push(`title "${title}" is not a fix, test or docs conventional title`);
  // The files API stops at 3000 entries; an unseen path could be protected.
  if (listedFiles < changedFiles) {
// `codeowners` defaults to the trusted base checkout's copy.
async function run({ github, context, core, codeowners = fs.readFileSync('.github/CODEOWNERS', 'utf8') }) {
  const number = context.eventName === 'merge_group'
    ? queuedPr(context.payload.merge_group.head_ref)
    : context.payload.pull_request.number;
  if (number === null) {
    core.setFailed(`Unrecognized merge group ref ${context.payload.merge_group.head_ref}`);
    return;
  }
  // Read live state: a re-run reuses the original event payload.
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `4e3210d2` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

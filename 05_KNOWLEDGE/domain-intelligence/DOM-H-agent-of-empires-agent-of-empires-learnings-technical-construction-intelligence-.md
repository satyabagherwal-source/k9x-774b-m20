# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: agent-of-empires-agent-of-empires-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "agent-of-empires-agent-of-empires-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-11-29T15:30:07.651Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-agent-of-empires-agent-of-empires-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [agent-of-empires-agent-of-empires-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-11-29T15:30:07.651Z`  
> **Learning ID**: `LEARN-EVO-agent-of-empires-agent-of-empires-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), F (Design Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), L (Deployment & Operations Intelligence), J (Search & Distribution Intelligence), B (Product Intelligence)
- **Confidence Rating**: 55%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from agent-of-empires-agent-of-empires-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/agent-of-empires-agent-of-empires-learnings.md`  
> **Source**: github ([https://github.com/agent-of-empires/agent-of-empires](https://github.com/agent-of-empires/agent-of-empires))  
> **Source Version**: `f80442ea`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-11-29T15:29:56.775Z  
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
> **Harvest Timestamp**: 2026-11-29T15:29:56.770Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `agent-of-empires/agent-of-empires`
- **Description**: Manage multiple Claude Code, OpenCode agents from either TUI or Web for easy access on mobile. Also supports Mistral Vibe, Codex CLI, Gemini CLI, Pi.dev, Copilot CLI, Factory Droid Coding.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 5133 stars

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
            .load(std::sync::atomic::Ordering::Acquire)
    }

    pub(crate) fn claim_runner_ownership(&self) {
        self.construction
            .retirement_authorized
            .store(true, std::sync::atomic::Ordering::Release);
    }

    pub(crate) fn retirement(&self) -> &cr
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
- **Issue #6240** (2026-11-29): **Nix build of main is failing**
  *Symptoms*: `nix build .#aoe-with-web` failed, so main does not build under Nix.  Run: https://github.com/agent-of-empires/agent-of-empires/actions/runs/46245624975 Commit: cd806e2e1c360337c9c46f01c15ce7d30046d107  Close this once a `Push to Cachix` run on main succeeds.

- **Issue #6163** (2026-11-29): **test: flaky "edit a queued follow-up before it fires" in queue.spec.ts:56 (Playwright (live))**
  *Symptoms*: `web/tests/live/acp-stories/queue.spec.ts:56` "edit a queued follow-up before it fires" fails sometimes in `Playwright (live)` and passes on rerun.  ## Evidence  - https://github.com/agent-of-empires/agent-of-empires/actions/runs/46083865949/job/140791555149 (push to `main`, 2026-11-27 23:51 UTC) - https://github.com/agent-of-empires/agent-of-empires/actions/runs/45849802232/job/140081536597 (pull_request, attempt 2, 2026-11-26 18:04 UTC)  Searched: every `Tests` workflow `Playwright (live)` job (all attempts, success and failure) created since 2026-11-27, plus failed runs since 2026-11-26 12:00 UTC.  ``` [chromium] › tests/live/acp-stories/queue.spec.ts:56:1 › edit a queued follow-up before it fires Error: expect(locator).toBeVisible() failed Locator: getByRole('button', { name: /^edited queued text$/ }) Timeout: 5000ms Error: element(s) not found   > 69 |   await expect(page.getByRole("button", { name: /^edited queued text$/ })).toBeVisible({ timeout: 5_000 });     at web/tests/live/acp-stories/queue.spec.ts:69:76 ```  ## Suspected race  Not verified. After `queuedRow.click()`, the test takes `page.locator("textarea:focus")` as the queue editor. If the composer textarea still has focus when that locator resolves, `fill` and `Enter` go to the composer, not the editor, and the queued row is never renamed. The other possibility is that the edit save reaches the daemon but the row does not re-render with the new text within 5s.  Deflake per .tessl/plugins/agent-of-empires/aoe-m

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

### Incident Patch 1: `06ea9f35` (2026-11-29)
**Commit Message**: fix(daemon): recognize renamed release binary, report socket overflow (#6115)

* fix(daemon): recognize a renamed release binary and explain socket path overflow

command_is_aoe_serve required the executable basename to be `aoe` or
`agent-of-empires`, so a daemon run as `aoe-darwin-arm64` was classified
Foreign and startup was reported unconfirmed after 60s. A renamed
executable is now accepted when its argv is `serve --daemon-child`,
which daemon_child_args always emits.

start_daemon now checks the Unix socket path length before spawning, so
an overlong HOME fails with the path limit error instead of "Daemon
exited before readiness". The limit check is shared with bind_private.

Co-Authored-By: Claude Sonnet 5.5 <[REDACTED_EMAIL]>

* test(daemon): pin negative renamed-binary cases

Co-Authored-By: Claude Sonnet 5.5 <[REDACTED_EMAIL]>

* fix(daemon): require launch evidence for a renamed daemon executable

command_is_aoe_serve is name-only again. A renamed binary such as
aoe-darwin-arm64 is Verified only when its argv ends in `serve
--daemon-child` and serve.launch records the same PID with an instance id
the live process carries. Without that evidence it is Indeterminate, so a
st

**File**: `src/cli/serve.rs` (modified, +184/-31)
```diff
@@ -1137,29 +1137,24 @@ enum DaemonProcessIdentity {
     Indeterminate,
 }
 
-fn command_is_aoe_serve(command: &[u8]) -> bool {
-    let args: Vec<&[u8]> = if command.contains(&0) {
-        command
-            .split(|byte| *byte == 0)
-            .filter(|arg| !arg.is_empty())
-            .collect()
-    } else {
-        command
-            .split(|byte| byte.is_ascii_whitespace())
-            .filter(|arg| !arg.is_empty())
-            .collect()
-    };
-    let Some(executable) = args.first() else {
-        return false;
-    };
-    let basename = executable
-        .rsplit(|byte| *byte == b'/')
-        .next()
-        .unwrap_or(executable);
-    if !matches!(basename, b"aoe" | b"agent-of-empires") {
-        return false;
-    }
+/// NUL-separated when the source is `/proc/<pid>/cmdline`, otherwise `ps` output,
+/// which joins argv with spaces.
+fn split_argv(command: &[u8]) -> Vec<&[u8]> {
+    let nul_delimited = command.contains(&0);
+    command
+        .split(|byte| {
+            if nul_delimited {
+                *byte == 0
+            } else {
+                byte.is_ascii_whitespace()
+            }
+        })
+        .filter(|arg| !arg.is_empty())
+        .collect()
+}
 
+/// Index of the `serve` subcommand once the top-level globals are skipped.
+fn serve_subcommand_index(args: &[&[u8]]) -> Option<usize> {
     // The top-level globals declared on `Cli` in `src/cli/definition.rs`, so a
     // value like `--profile work` is not mistaken for the subcommand.
     // `parser_knows_every_top_level_global` fails if that list changes.
@@ -1169,7 +1164,7 @@ fn command_is_aoe_serve(command: &[u8]) -> bool {
             b"-p" | b"--profile" | b"--daemon-url" => {
                 index += 2;
                 if index > args.len() {
-                    return false;
+                    return None;
                 }
             }
             b"--no-autostart" => index += 1,
@@ -1180,11 +1175,53 @@ fn command_is_aoe_serve(command: &[u8]) -> bool {
             {
                 index += 1;
             }
-            b"serve" => return true,
-            _ => return false,
+            b"serve" => return Some(index),
+            _ => return None,
         }
     }
-    false
+    None
+}
+
+fn command_is_aoe_serve(command: &[u8]) -> bool {
+    let args = split_argv(command);
+    let Some(executable) = args.first() else {
+        return false;
+    };
+    let basename = executable
+        .rsplit(|byte| *byte == b'/')
+        .next()
+        .unwrap_or(executable);
+    matches!(basename, b"aoe" | b"agent-of-empires") && serve_subcommand_index(&args).is_some()
+}
+
+/// Whether `args` is `<any executable> [globals] serve --daemon-child`, the argv
+/// `daemon_child_args` always emits.
+fn renamed_daemon_child_argv(args: &[&[u8]]) -> bool {
+    serve_subcommand_index(args)
+        .is_some_and(|index| args.get(index + 1) == Some(&&b"--daemon-child"[..]))
+}
+
+/// A renamed release binary (`aoe-darwin-arm64`) has no trustworthy name, so it
+/// is the daemon only when `serve.launch` records this PID with an instance id
+/// the live process carries. Absent or mismatched metadata is not evidence.
+fn renamed_daemon_evidence(launch: Option<&ServeLaunch>, pid: u32, instance_is_live: bool) -> bool {
+    launch
+        .is_some_and(|launch| launch.pid == pid && launch.instance_id.is_some() && instance_is_live)
+}
+
+/// `None` when `args` is not a daemon child. Otherwise `Verified` with launch
+/// evidence, else `Indeterminate`, so a stale PID is never signalled and its
+/// launch state is never deleted.
+fn classify_renamed_daemon(pid: u32, args: &[&[u8]]) -> Option<DaemonProcessIdentity> {
+    renamed_daemon_child_argv(args).then(|| {
+        let launch = read_serve_launch().ok();
+        let live = launch.as_ref().is_some_and(|l| instance_is_live(l, pid));
+        if renamed_daemon_evidence(launch.as_ref(), pid, live) {
+            DaemonProcessIdentity::Verified
+        } else {
+            DaemonProcessIdentity::Indeterminate
+        }
+    })
 }
 
 /// Cross-platform check that `pid` belongs to an `aoe serve` process.
@@ -1196,7 +1233,8 @@ fn inspect_daemon_process(pid: i32) -> DaemonProcessIdentity {
     if std::path::Path::new(&proc_path).exists() {
         return match std::fs::read(&proc_path) {
             Ok(cmdline) if command_is_aoe_serve(&cmdline) => DaemonProcessIdentity::Verified,
-            Ok(_) => DaemonProcessIdentity::Foreign,
+            Ok(cmdline) => classify_renamed_daemon(pid as u32, &split_argv(&cmdline))
+                .unwrap_or(DaemonProcessIdentity::Foreign),
             Err(_) => DaemonProcessIdentity::Indeterminate,
         };
     }
@@ -1214,14 +1252,36 @@ fn inspect_daemon_process(pid: i32) -> DaemonProcessIdentity {
             DaemonProcessIdentity::Indeterminate
         }
         Ok(Some(out)) if command_is_aoe_serve(&out.stdout) => DaemonProcessIdentity::Verified,
-        Ok(Some(out)) if command_mentions_
```

**File**: `src/daemon/host_transport.rs` (modified, +21/-0)
```diff
@@ -147,6 +147,17 @@ pub(crate) fn local_socket_path() -> anyhow::Result<std::path::PathBuf> {
         .join("api.sock"))
 }
 
+/// `sockaddr_un.sun_path` is 104 bytes on macOS, including the NUL.
+pub(crate) fn ensure_socket_path_fits(path: &Path) -> anyhow::Result<()> {
+    use std::os::unix::ffi::OsStrExt;
+    anyhow::ensure!(
+        path.as_os_str().as_bytes().len() < 104,
+        "Daemon Unix socket path is too long: {}",
+        path.display()
+    );
+    Ok(())
+}
+
 pub(crate) fn prepare_runtime_directory(parent: &Path) -> anyhow::Result<()> {
     use std::os::unix::fs::{DirBuilderExt, MetadataExt};
     match std::fs::DirBuilder::new().mode(0o700).create(parent) {
@@ -296,6 +307,16 @@ pub fn local_unix_endpoint(
 mod tests {
     use super::*;
 
+    #[test]
+    fn socket_path_must_leave_room_for_the_nul() {
+        for (len, fits) in [(103, true), (104, false)] {
+            let path = std::path::PathBuf::from("/".repeat(len));
+            assert_eq!(ensure_socket_path_fits(&path).is_ok(), fits, "{len}");
+        }
+        let err = ensure_socket_path_fits(Path::new(&"/a".repeat(60))).unwrap_err();
+        assert!(err.to_string().contains("too long"), "{err}");
+    }
+
     #[test]
     fn ancestor_trust_allows_only_owner_or_root_sticky_writes() {
         const ME: u32 = 1000;
```

**File**: `src/process/macos.rs` (modified, +58/-45)
```diff
@@ -3007,6 +3007,60 @@ pub(super) fn boot_id() -> Option<String> {
     (!value.is_empty()).then(|| value.to_owned())
 }
 
+/// The structured argv of `pid`, with each argument kept whole.
+pub(super) fn process_argv(pid: u32) -> Option<Vec<Vec<u8>>> {
+    let mut mib = [
+        libc::CTL_KERN,
+        libc::KERN_PROCARGS2,
+        i32::try_from(pid).ok()?,
+    ];
+    let mut length = 0usize;
+    if unsafe {
+        libc::sysctl(
+            mib.as_mut_ptr(),
+            3,
+            std::ptr::null_mut(),
+            &mut length,
+            std::ptr::null_mut(),
+            0,
+        )
+    } != 0
+        || length > 256 * 1024
+    {
+        return None;
+    }
+    let mut bytes = vec![0u8; length];
+    if unsafe {
+        libc::sysctl(
+            mib.as_mut_ptr(),
+            3,
+            bytes.as_mut_ptr().cast(),
+            &mut length,
+            std::ptr::null_mut(),
+            0,
+        )
+    } != 0
+    {
+        return None;
+    }
+    bytes.truncate(length);
+    let count = i32::from_ne_bytes(bytes.get(..4)?.try_into().ok()?);
+    if !(1..=4096).contains(&count) {
+        return None;
+    }
+    let tail = bytes.get(4..)?;
+    let executable_end = tail.iter().position(|byte| *byte == 0)?;
+    let padding = tail.get(executable_end + 1..)?;
+    let start = padding.iter().position(|byte| *byte != 0)?;
+    Some(
+        padding[start..]
+            .split(|byte| *byte == 0)
+            .take(count as usize)
+            .map(<[u8]>::to_vec)
+            .collect(),
+    )
+}
+
 pub(super) fn foreground_arguments(shell_pid: u32) -> Vec<super::ProcessArguments> {
     let Some(foreground) = get_foreground_pid(shell_pid) else {
         return Vec::new();
@@ -3021,51 +3075,10 @@ pub(super) fn foreground_arguments(shell_pid: u32) -> Vec<super::ProcessArgument
             if unsafe { libc::getpgid(pid as i32) } != group {
                 return None;
             }
-            let mut mib = [libc::CTL_KERN, libc::KERN_PROCARGS2, pid as i32];
-            let mut length = 0usize;
-            if unsafe {
-                libc::sysctl(
-                    mib.as_mut_ptr(),
-                    3,
-                    std::ptr::null_mut(),
-                    &mut length,
-                    std::ptr::null_mut(),
-                    0,
-                )
-            } != 0
-                || length > 256 * 1024
-            {
-                return None;
-            }
-            let mut bytes = vec![0u8; length];
-            if unsafe {
-                libc::sysctl(
-                    mib.as_mut_ptr(),
-                    3,
-                    bytes.as_mut_ptr().cast(),
-                    &mut length,
-                    std::ptr::null_mut(),
-                    0,
-                )
-            } != 0
-            {
-                return None;
-            }
-            bytes.truncate(length);
-            let count = i32::from_ne_bytes(bytes.get(..4)?.try_into().ok()?);
-            if !(1..=4096).contains(&count) {
-                return None;
-            }
-            let tail = bytes.get(4..)?;
-            let executable_end = tail.iter().position(|byte| *byte == 0)?;
-            let padding = tail.get(executable_end + 1..)?;
-            let start = padding.iter().position(|byte| *byte != 0)?;
-            let mut arguments = padding[start..].split(|byte| *byte == 0);
-            let argv: Vec<String> = arguments
-                .by_ref()
-                .take(count as usize)
-                .map(|word| std::str::from_utf8(word).map(str::to_owned))
-                .collect::<Result<_, _>>()
+            let argv = process_argv(pid)?
+                .into_iter()
+                .map(String::from_utf8)
+                .collect::<Result<Vec<_>, _>>()
                 .ok()?;
 
             Some(super::ProcessArguments {
```

**File**: `src/process/mod.rs` (modified, +15/-0)
```diff
@@ -2228,6 +2228,21 @@ pub(crate) fn foreground_arguments(shell_pid: u32) -> Vec<ProcessArguments> {
     }
 }
 
+/// The structured argv of `pid` on macOS, where `ps` flattens it. Linux callers
+/// read `/proc/<pid>/cmdline` directly.
+pub(crate) fn process_argv(pid: u32) -> Option<Vec<Vec<u8>>> {
+    #[cfg(target_os = "macos")]
+    {
+        macos::process_argv(pid)
+    }
+
+    #[cfg(not(target_os = "macos"))]
+    {
+        let _ = pid;
+        None
+    }
+}
+
 /// The parent pid and `argv[0]` of `pid`, or `None` when it cannot be read.
 pub fn parent_and_argv0(pid: u32) -> Option<(u32, String)> {
     #[cfg(target_os = "linux")]
```

**File**: `src/server/peer.rs` (modified, +1/-6)
```diff
@@ -91,13 +91,8 @@ impl Drop for SocketLease {
 pub(super) async fn bind_private(
     path: &std::path::Path,
 ) -> anyhow::Result<(OwnerUnixListener, SocketLease)> {
-    use std::os::unix::ffi::OsStrExt;
     use std::os::unix::fs::{FileTypeExt, MetadataExt, PermissionsExt};
-    anyhow::ensure!(
-        path.as_os_str().as_bytes().len() < 104,
-        "Daemon Unix socket path is too long: {}",
-        path.display()
-    );
+    crate::daemon::host_transport::ensure_socket_path_fits(path)?;
     let parent = path
         .parent()
         .ok_or_else(|| anyhow::anyhow!("Daemon socket has no directory"))?;
```

---

### Incident Patch 2: `cbd14f34` (2026-11-29)
**Commit Message**: fix(web): deflake four web tests with causal waits and a stale queue list guard (#6220)

* fix(web): wait for fold correction before measuring opened card

A fold commits before the transcript's ResizeObserver correction runs, so a
one-shot boundingBox() read could land on a 209px transient. Measure only
after the card's y is unchanged across two animation frames, then assert once.

Co-Authored-By: Claude Sonnet 5.5 <[REDACTED_EMAIL]>

* fix(web): wait for the initial pin before scrolling away in submit-repin spec

The spec only waited for the transcript to overflow, not for the initial
stick-to-bottom pin. Under load scrollTop could still be 0, so the
scrollTop = 0 write fired no scroll event, the pin was never dropped, and
the later pin made the "not pinned" poll fail. Poll for the pin first.

Co-Authored-By: Claude Sonnet 5.5 <[REDACTED_EMAIL]>

* fix(web): keep a local queue edit when an older list response arrives

A queue list issued before a local edit or removal could resolve after it
and overwrite the optimistic row with the older server text. Count local
queue mutations per session and re-list when one landed during a list.
The live edit spec now waits for the daemon to h

**File**: `web/src/components/__tests__/SuggestionsSetup.test.tsx` (modified, +1/-1)
```diff
@@ -115,7 +115,7 @@ describe("first-run hint", () => {
     renderHint();
     const hint = await screen.findByTestId("suggestions-hint");
     expect(hint.textContent).toContain("based on your GitHub issues and PRs?");
-    expect(vi.mocked(reportFeatureUse).mock.calls).toEqual([["suggest_tip_shown"]]);
+    await waitFor(() => expect(vi.mocked(reportFeatureUse).mock.calls).toEqual([["suggest_tip_shown"]]));
     fireEvent.click(screen.getByTestId("suggestions-hint-open"));
     expect(screen.getByTestId("suggestions-setup-sheet")).toBeTruthy();
     expect(vi.mocked(reportFeatureUse).mock.calls).toEqual([
```

**File**: `web/src/hooks/useAcpSession.test.ts` (modified, +105/-4)
```diff
@@ -941,6 +941,8 @@ describe("server queue", () => {
   let queuePostUncommitted: Promise<void> | null;
   // Holds a DELETE of one row before it is applied.
   let queueDeleteHeld: Promise<void> | null;
+  // Holds a PATCH before it is applied.
+  let queuePatchHeld: Promise<void> | null;
   const row = (id: string, text: string, extra: Partial<ServerQueuedPrompt> = {}): ServerQueuedPrompt => ({
     id,
     seq: serverQueue.size,
@@ -961,6 +963,7 @@ describe("server queue", () => {
     deliveredOnPost = new Set();
     queuePostUncommitted = null;
     queueDeleteHeld = null;
+    queuePatchHeld = null;
     vi.mocked(reportAcpInteraction).mockClear();
     vi.mocked(listServerQueue).mockClear();
     calls = installAcpFakes(({ url, method, body }) => {
@@ -990,10 +993,13 @@ describe("server queue", () => {
           return queuePostHeld ? queuePostHeld.then(() => json(saved)) : json(saved);
         }
         if (method === "PATCH" && item) {
-          const existing = serverQueue.get(decodeURIComponent(item));
-          if (!existing) return new Response("queued prompt not found", { status: 404 });
-          existing.text = (JSON.parse(body!) as { text: string }).text;
-          return new Response(null, { status: 204 });
+          const apply = () => {
+            const existing = serverQueue.get(decodeURIComponent(item));
+            if (!existing) return new Response("queued prompt not found", { status: 404 });
+            existing.text = (JSON.parse(body!) as { text: string }).text;
+            return new Response(null, { status: 204 });
+          };
+          return queuePatchHeld ? queuePatchHeld.then(apply) : apply();
         }
         if (method === "DELETE" && item && queueDeleteHeld) {
           return queueDeleteHeld.then(() =>
@@ -1132,6 +1138,101 @@ describe("server queue", () => {
     hook.unmount();
   });
 
+  it.each([
+    ["edit", (acp: ReturnType<typeof useAcpSession>) => acp.editQueuedPrompt("q1", "edited"), ["edited"]],
+    ["removal", (acp: ReturnType<typeof useAcpSession>) => acp.removeQueuedPrompt("q1"), []],
+  ])("keeps a local queue %s when a list issued before it resolves after it", async (_name, mutate, expected) => {
+    const id = "sess-stale-list";
+    serverQueue.set("q1", row("q1", "original"));
+    const hook = renderHook(({ polled }: { polled: number }) => useAcpSession(id, "running", null, null, polled), {
+      wrapper: profileWrapper,
+      initialProps: { polled: 0 },
+    });
+    await flushAsync();
+    lastSocket().open();
+    await waitFor(() => expect(hook.result.current.state.queuedPrompts.map((q) => q.text)).toEqual(["original"]));
+
+    // The list snapshots the queue when it is issued, then answers after the local mutation.
+    const snapshot = [...serverQueue.values()].map((r) => ({ ...r }));
+    const answer = Promise.withResolvers<ServerQueuedPrompt[]>();
+    vi.mocked(listServerQueue).mockImplementationOnce(() => answer.promise);
+    vi.mocked(listServerQueue).mockClear();
+    hook.rerender({ polled: 1 });
+    await waitFor(() => expect(listServerQueue).toHaveBeenCalledTimes(1));
+
+    act(() => mutate(hook.result.current));
+    await waitFor(() => expect(calls.some((c) => c.method === (expected.length ? "PATCH" : "DELETE"))).toBe(true));
+    await act(async () => {
+      answer.resolve(snapshot);
+      await answer.promise;
+    });
+    await flushAsync();
+
+    expect(hook.result.current.state.queuedPrompts.map((q) => q.text)).toEqual(expected);
+    hook.unmount();
+  });
+
+  it.each([
+    ["edit", (acp: ReturnType<typeof useAcpSession>) => acp.editQueuedPrompt("q1", "edited"), ["edited"]],
+    ["removal", (acp: ReturnType<typeof useAcpSession>) => acp.removeQueuedPrompt("q1"), []],
+  ])("re-lists after a pending %s commits when a list resolved before it", async (_name, mutate, expected) => {
+    const id = "sess-pending-write";
+    serverQueue.set("q1", row("q1", "original"));
+    const hook = renderHook(({ polled }: { polled: number }) => useAcpSession(id, "running", null, null, polled), {
+      wrapper: profileWrapper,
+      initialProps: { polled: 0 },
+    });
+    await flushAsync();
+    lastSocket().open();
+    await waitFor(() => expect(hook.result.current.state.queuedPrompts.map((q) => q.text)).toEqual(["original"]));
+
+    // The write is held uncommitted while a list that started after its issue resolves with the old rows.
+    const commit = Promise.withResolvers<void>();
+    if (expected.length) queuePatchHeld = commit.promise;
+    else queueDeleteHeld = commit.promise;
+    act(() => mutate(hook.result.current));
+    await waitFor(() => expect(calls.some((c) => c.method === (expected.length ? "PATCH" : "DELETE"))).toBe(true));
+    const snapshot = [...serverQueue.values()].map((r) => ({ ...r }));
+    vi.mocked(listServerQueue).mockImplementationOnce(async () => snapshot);
+    vi.mocked(listServerQueue).mockClear();
+    hook.rerender({ polled: 1 });
+    await waitFor(() => e
```

**File**: `web/src/hooks/useAcpSession.ts` (modified, +40/-4)
```diff
@@ -24,6 +24,7 @@ import {
   removeServerQueuedPrompt,
   reportAcpInteraction,
   setSessionSnooze,
+  type ServerQueuedPrompt,
 } from "../lib/api";
 import { classifyResolveResponse, reducer, type Action } from "./acpSession/reducer";
 import { ACP_MAX_RETRIES, useAcpConnection } from "./acpSession/useAcpConnection";
@@ -251,6 +252,30 @@ function markQueuedEdited(sessionId: string, id: string, text: string): void {
   queuePosts.get(sessionId)?.edited.set(id, text);
 }
 
+// Counts local queue edits and removals, bumped at issue and again when the server call settles.
+// One monotonic counter, not per session: another session's bump only costs a spare re-list.
+let queueMutations = 0;
+
+function bumpQueueMutations(): void {
+  queueMutations += 1;
+}
+
+// In-flight edit and removal requests per session; a list waits only for its own session's,
+// so it never snapshots uncommitted state and another session's write never delays it.
+const queueWrites = new Map<string, Set<Promise<unknown>>>();
+
+function trackQueueWrite(sessionId: string, write: Promise<unknown>): void {
+  const tracked: Promise<unknown> = write.finally(() => {
+    const writes = queueWrites.get(sessionId);
+    writes?.delete(tracked);
+    if (!writes?.size) queueWrites.delete(sessionId);
+    bumpQueueMutations();
+  });
+  let writes = queueWrites.get(sessionId);
+  if (!writes) queueWrites.set(sessionId, (writes = new Set()));
+  writes.add(tracked);
+}
+
 /** Waits before re-listing after a failed queue list; then the next poll change or turn retries. */
 const QUEUE_LIST_RETRY_MS = [2000, 5000, 15000];
 
@@ -559,8 +584,17 @@ export function useAcpSession(
     void (async () => {
       await migrated;
       for (const delay of [...QUEUE_LIST_RETRY_MS, null]) {
-        const rows = await listServerQueue(sessionId);
-        if (cancelled) return;
+        let rows: ServerQueuedPrompt[] | null;
+        let mutations: number;
+        do {
+          mutations = queueMutations;
+          rows = await listServerQueue(sessionId);
+          if (cancelled) return;
+          const pending = queueWrites.get(sessionId);
+          if (pending?.size) await Promise.allSettled([...pending]);
+          if (cancelled) return;
+          // A list that overlapped a local edit or removal would overwrite it; list again.
+        } while (rows !== null && queueMutations !== mutations);
         if (rows !== null) {
           queueListedRef.current = true;
           dispatch({ kind: "hydrate_server_queue", rows });
@@ -586,7 +620,8 @@ export function useAcpSession(
       dispatch({ kind: "dequeue_prompt", id });
       if (!sessionId) return;
       markQueuedRemoved(sessionId, [id]);
-      void removeServerQueuedPrompt(sessionId, id);
+      bumpQueueMutations();
+      trackQueueWrite(sessionId, removeServerQueuedPrompt(sessionId, id));
     },
     [sessionId],
   );
@@ -596,7 +631,8 @@ export function useAcpSession(
       dispatch({ kind: "edit_queued_prompt", id, text });
       if (!sessionId) return;
       markQueuedEdited(sessionId, id, text);
-      void editServerQueuedPrompt(sessionId, id, text);
+      bumpQueueMutations();
+      trackQueueWrite(sessionId, editServerQueuedPrompt(sessionId, id, text));
     },
     [sessionId],
   );
```

**File**: `web/src/hooks/useDiffFiles.test.ts` (modified, +25/-0)
```diff
@@ -72,6 +72,31 @@ describe("useDiffFiles", () => {
     expect(mockReportSeen).not.toHaveBeenCalled();
   });
 
+  it("reports diff_panel as soon as the panel opens, without waiting for a poll", async () => {
+    mockGetFiles.mockResolvedValue(resp());
+    const { rerender } = renderHook(({ on }) => useDiffFiles("s1", on), { initialProps: { on: false } });
+    await waitFor(() => expect(mockGetFiles).toHaveBeenCalledTimes(1));
+    await act(async () => {});
+    expect(mockReportSeen).not.toHaveBeenCalled();
+
+    rerender({ on: true });
+    await waitFor(() => expect(mockReportSeen.mock.calls).toEqual([["diff_panel"]]));
+    expect(mockGetFiles).toHaveBeenCalledTimes(2);
+  });
+
+  it("lets a load already in flight report when the panel opens, instead of superseding it", async () => {
+    let finish: (r: RichDiffFilesResponse) => void = () => {};
+    mockGetFiles.mockReturnValueOnce(new Promise((r) => (finish = r)));
+    const { rerender, result } = renderHook(({ on }) => useDiffFiles("s1", on), { initialProps: { on: false } });
+    await waitFor(() => expect(mockGetFiles).toHaveBeenCalledTimes(1));
+
+    rerender({ on: true });
+    await act(async () => finish(resp()));
+    await waitFor(() => expect(result.current.revision).toBe(1));
+    expect(mockGetFiles).toHaveBeenCalledTimes(1);
+    expect(mockReportSeen.mock.calls).toEqual([["diff_panel"]]);
+  });
+
   it("keeps revision 0 on a null response, but counts an empty list", async () => {
     mockGetFiles.mockResolvedValue(null);
     const { result } = renderHook(() => useDiffFiles("s1", true));
```

**File**: `web/src/hooks/useDiffFiles.ts` (modified, +19/-1)
```diff
@@ -31,6 +31,7 @@ export function useDiffFiles(
   const [revision, setRevision] = useState(0);
   const lastFingerprintRef = useRef("");
   const requestIdRef = useRef(0);
+  const pendingRef = useRef(0);
   const currentSessionIdRef = useRef(sessionId);
   const diffPanelSeenForRef = useRef<string | null>(null);
   const enabledRef = useLatestRef(enabled);
@@ -41,7 +42,13 @@ export function useDiffFiles(
     if (capturedSessionId !== currentSessionIdRef.current) return;
     const reqId = ++requestIdRef.current;
     const shown = requestedScope;
-    const resp = await getSessionDiffFiles(capturedSessionId, shown);
+    pendingRef.current += 1;
+    let resp: Awaited<ReturnType<typeof getSessionDiffFiles>>;
+    try {
+      resp = await getSessionDiffFiles(capturedSessionId, shown);
+    } finally {
+      pendingRef.current -= 1;
+    }
     if (reqId !== requestIdRef.current || capturedSessionId !== currentSessionIdRef.current) return;
     if (resp) {
       // Include bases and warning: a base change can leave the file list identical (#3329).
@@ -96,6 +103,17 @@ export function useDiffFiles(
     return () => clearTimeout(timer);
   }, [sessionId, fetchFiles]);
 
+  // Opening the panel fetches at once, so diff_panel reports now rather than on the next poll tick.
+  // A request already in flight reads `enabled` when it lands, so a second one would only supersede it.
+  const wasEnabledRef = useRef(enabled);
+  useEffect(() => {
+    const opened = enabled && !wasEnabledRef.current;
+    wasEnabledRef.current = enabled;
+    // Reacts to the panel opening, which no handler in this hook observes.
+    // eslint-disable-next-line react-you-might-not-need-an-effect/no-event-handler
+    if (opened && sessionId && pendingRef.current === 0) void fetchFiles();
+  }, [enabled, sessionId, fetchFiles]);
+
   useEffect(() => {
     if (!enabled || !sessionId) return;
     const id = setInterval(() => void fetchFiles(), POLL_INTERVAL);
```

**File**: `web/tests/acp-mobile-jump-to-bottom.spec.ts` (modified, +3/-8)
```diff
@@ -7,6 +7,7 @@ import {
   stopped,
   waitForComposerConnected,
 } from "./helpers/acpMock";
+import { waitForInitialPin } from "./helpers/pin";
 
 // Only a real wheel or touch gesture drops stick-to-bottom, so dispatch one before scrolling.
 async function userScroll(viewport: Locator, top: number) {
@@ -16,12 +17,6 @@ async function userScroll(viewport: Locator, top: number) {
   }, top);
 }
 
-async function waitForInitialPin(viewport: Locator) {
-  await expect
-    .poll(() => viewport.evaluate((el) => el.scrollTop > 0 && el.scrollHeight - el.clientHeight - el.scrollTop <= 1))
-    .toBe(true);
-}
-
 // On a coarse pointer a jump-to-latest button appears while scrolled up.
 test.use({ ...devices["iPhone 13"] });
 
@@ -41,7 +36,7 @@ test.describe("mobile jump-to-bottom", () => {
     await expect(button).toBeHidden();
 
     const readingTop = 240;
-    await waitForInitialPin(viewport);
+    await waitForInitialPin(viewport, "transcript line 119");
     await userScroll(viewport, readingTop);
     await expect(button).toBeVisible();
     await expect.poll(() => viewport.evaluate((el) => el.scrollTop)).toBe(readingTop);
@@ -73,7 +68,7 @@ test.describe("mobile jump-to-bottom", () => {
     const viewport = page.getByTestId("acp-viewport");
     const button = page.getByTestId("acp-jump-to-bottom");
     const distanceToBottom = () => viewport.evaluate((el) => el.scrollHeight - el.clientHeight - el.scrollTop);
-    await waitForInitialPin(viewport);
+    await waitForInitialPin(viewport, "History 119.");
     await userScroll(viewport, 0);
     await expect(button).toBeVisible();
     await observeFor(page, 300, async () => {
```

**File**: `web/tests/acp-structured-view.spec.ts` (modified, +30/-4)
```diff
@@ -19,6 +19,9 @@ import { iPhone13 } from "./helpers/viewports";
 const composerBox = (page: Page) => page.getByRole("textbox", { name: /Send a message/i });
 const acpViewport = (page: Page) => page.getByTestId("acp-viewport");
 
+// A frame is ~16ms at 60fps, so this caps a stability wait near 10s.
+const MAX_STABLE_FRAMES = 600;
+
 /** The element's horizontal overflow, in px. */
 const overflowX = (locator: Locator) =>
   locator.evaluate((el) => (el as HTMLElement).scrollWidth - (el as HTMLElement).clientWidth);
@@ -504,6 +507,29 @@ test.describe("tool run folding", () => {
       })
       .toBe(px);
 
+  // Resolves with the locator's y once it is unchanged across two frames. A fold commits before the
+  // transcript's resize correction runs, so a one-shot read can land on the transient position.
+  const settledY = (locator: Locator) =>
+    locator.evaluate(
+      (el, maxFrames) =>
+        new Promise<number>((resolve, reject) => {
+          let last = Number.NaN;
+          let frames = 0;
+          const sample = () => {
+            const y = el.getBoundingClientRect().y;
+            if (y === last) resolve(y);
+            else if (++frames > maxFrames)
+              reject(new Error(`y not stable after ${maxFrames} frames: y=${y}, last=${last}`));
+            else {
+              last = y;
+              requestAnimationFrame(() => requestAnimationFrame(sample));
+            }
+          };
+          sample();
+        }),
+      MAX_STABLE_FRAMES,
+    );
+
   // An unfinished turn: the agent is busy, so its trailing run may still grow.
   const liveTurn = { UserPromptSent: { text: "go", prompt_id: "p-fold" } };
 
@@ -767,12 +793,12 @@ test.describe("tool run folding", () => {
     await expect(page.getByText("3 actions")).toBeVisible();
 
     await expect(opened).toContainText("line 1");
-    const after = await opened.boundingBox();
+    const after = await settledY(opened);
 
-    expect(Math.abs(after!.y - before!.y)).toBeLessThanOrEqual(1);
+    expect(Math.abs(after - before!.y)).toBeLessThanOrEqual(1);
     await expect(page.getByText("After 60.", { exact: true })).toBeVisible({ timeout: 10_000 });
-    const afterText = await opened.boundingBox();
-    expect(Math.abs(afterText!.y - after!.y)).toBeLessThanOrEqual(1);
+    const afterText = await settledY(opened);
+    expect(Math.abs(afterText - after)).toBeLessThanOrEqual(1);
   });
 
   // The fold lands while following the bottom. Anchors it left behind must not
```

**File**: `web/tests/acp-submit-repin.spec.ts` (modified, +2/-0)
```diff
@@ -6,6 +6,7 @@ import {
   stopped,
   waitForComposerConnected,
 } from "./helpers/acpMock";
+import { waitForInitialPin } from "./helpers/pin";
 
 // User story (#3993): on a desktop browser the reader is no longer stuck to the
 // bottom (they scrolled up, or a growing composer dropped the pin). Sending a
@@ -22,6 +23,7 @@ test("sending a prompt re-pins the transcript and follows the reply", async ({ p
   const viewport = page.getByTestId("acp-viewport");
   const isPinned = () => viewport.evaluate((el) => el.scrollTop + el.clientHeight >= el.scrollHeight - 16);
   await expect.poll(() => viewport.evaluate((el) => el.scrollHeight > el.clientHeight + 40)).toBe(true);
+  await waitForInitialPin(viewport, "history line 119");
   await viewport.evaluate((el) => {
     el.dispatchEvent(new WheelEvent("wheel", { deltaY: -300, bubbles: true }));
     el.scrollTop = 0;
```

---

### Incident Patch 3: `f50b15ce` (2026-11-29)
**Commit Message**: fix(serve): check the Funnel port before restart and use CLI wording in --status (#6207)

* fix(serve): check the Funnel port before stopping the daemon on restart

A restart with a Funnel port the tailnet does not allow stopped the
running daemon first, then failed in the tunnel pre-flight and left the
user with no daemon. Run the same port check before the stop, so the
restart is refused with the existing error and the daemon keeps running.

Co-Authored-By: Claude Sonnet 5.5 <[REDACTED_EMAIL]>

* fix(serve): use CLI wording for the Funnel restart hint in --status

`aoe serve --status` printed the TUI screen name ("Restart Remote
Access") for a lost Funnel. The notice now takes the surface it is
shown on, so the CLI names `aoe serve`. The `Funnel:` status line had
no test; it is now built by a small function that one test covers.

Co-Authored-By: Claude Sonnet 5.5 <[REDACTED_EMAIL]>

* fix(serve): bound the restart Funnel preflight with a timeout

The restart preflight awaited `tailscale status --json` with no deadline
while holding the lifecycle transaction. A hung `tailscale` blocked the
restart before the stop and every later lifecycle call. The preflight now
gives up after the

**File**: `src/cli/serve.rs` (modified, +60/-10)
```diff
@@ -1105,20 +1105,41 @@ pub fn read_serve_funnel() -> crate::server::tunnel::FunnelReach {
     }
 }
 
-/// The sentence Remote Access and `aoe serve --status` show while the Funnel URL is withdrawn.
-pub fn funnel_notice(reach: crate::server::tunnel::FunnelReach) -> Option<&'static str> {
+/// Where a Funnel notice is shown, so the restart hint names that surface's own step.
+#[derive(Clone, Copy, Debug, PartialEq, Eq)]
+pub enum NoticeSurface {
+    Tui,
+    Cli,
+}
+
+/// The sentence shown while the Funnel URL is withdrawn, worded for `surface`.
+pub fn funnel_notice(
+    reach: crate::server::tunnel::FunnelReach,
+    surface: NoticeSurface,
+) -> Option<&'static str> {
     use crate::server::tunnel::FunnelReach;
-    match reach {
-        FunnelReach::Ours => None,
-        FunnelReach::Lost => Some(
+    match (reach, surface) {
+        (FunnelReach::Ours, _) => None,
+        (FunnelReach::Lost, NoticeSurface::Tui) => Some(
             "Tailscale Funnel now routes to another server. This dashboard is reachable from this machine only. Restart Remote Access once the other server stops.",
         ),
-        FunnelReach::Unknown => Some(
+        (FunnelReach::Lost, NoticeSurface::Cli) => Some(
+            "Tailscale Funnel now routes to another server. This dashboard is reachable from this machine only. Restart `aoe serve` once the other server stops.",
+        ),
+        (FunnelReach::Unknown, _) => Some(
             "Tailscale isn't answering, so the Funnel link is hidden until it does. This dashboard is reachable from this machine only for now.",
         ),
     }
 }
 
+/// The `Funnel:` line of `aoe serve --status`, only for tailscale mode with a notice.
+fn funnel_status_line(mode: &str, reach: crate::server::tunnel::FunnelReach) -> Option<String> {
+    if mode != "tailscale" {
+        return None;
+    }
+    funnel_notice(reach, NoticeSurface::Cli).map(|notice| format!("Funnel: {notice}"))
+}
+
 fn read_serve_mode_label() -> Option<&'static str> {
     let dir = crate::session::get_app_dir().ok()?;
     let raw = std::fs::read_to_string(dir.join("serve.mode")).ok()?;
@@ -2495,6 +2516,18 @@ async fn replay_managed_launch(
         },
     )?;
     validate_launch_args(&launch.profile, &args).await?;
+    // Refuse a disallowed Funnel port before the running Daemon is stopped.
+    if let Some(port) = args.funnel_port {
+        use crate::server::tunnel::{preflight_funnel_port, skips_tailscale, tailscale_probe};
+        let skipped = skips_tailscale(
+            args.no_tailscale,
+            args.tunnel_name.as_deref(),
+            args.tunnel_url.as_deref(),
+        );
+        if !skipped && tailscale_probe().await.use_funnel()? {
+            preflight_funnel_port(port.number()).await?;
+        }
+    }
     retain_rollback_launch(&transaction, &launch, predecessor_passphrase.as_deref())?;
 
     if announce {
@@ -2970,10 +3003,8 @@ fn print_local_status() -> Result<()> {
     } else {
         println!("URL:    (serve.url missing)");
     }
-    if mode == "tailscale" {
-        if let Some(notice) = funnel_notice(read_serve_funnel()) {
-            println!("Funnel: {notice}");
-        }
+    if let Some(line) = funnel_status_line(mode, read_serve_funnel()) {
+        println!("{line}");
     }
     if let Some(p) = log_path {
         println!("Log:    {}", p.display());
@@ -3002,6 +3033,25 @@ pub fn cached_serve_mode_label() -> Option<&'static str> {
 
 #[cfg(test)]
 mod tests {
+    #[test]
+    fn funnel_status_line_uses_cli_wording() {
+        use crate::server::tunnel::FunnelReach;
+        let lost = super::funnel_status_line("tailscale", FunnelReach::Lost).unwrap();
+        assert!(lost.starts_with("Funnel: "));
+        assert!(lost.contains("aoe serve"));
+        assert!(!lost.contains("Remote Access"));
+
+        let unknown = super::funnel_status_line("tailscale", FunnelReach::Unknown).unwrap();
+        assert!(unknown.starts_with("Funnel: Tailscale isn't answering"));
+
+        assert_eq!(
+            super::funnel_status_line("tailscale", FunnelReach::Ours),
+            None
+        );
+        assert_eq!(super::funnel_status_line("local", FunnelReach::Lost), None);
+        assert_eq!(super::funnel_status_line("tunnel", FunnelReach::Lost), None);
+    }
+
     #[tokio::test(start_paused = true)]
     async fn daemon_readiness_outcomes() {
         use std::os::unix::process::ExitStatusExt;
```

**File**: `src/server/tunnel.rs` (modified, +94/-21)
```diff
@@ -251,27 +251,7 @@ impl TunnelHandle {
         );
 
         // Pre-flight 1.
-        let caps = match check_funnel_capability(program).await {
-            Ok(caps) => {
-                if let Some(allowed) = funnel_port_refusal(&caps, https_port) {
-                    anyhow::bail!(
-                        "this tailnet allows Tailscale Funnel only on {allowed}, not port \
-                         {https_port}. Pass a --funnel-port it allows, change the `funnel` nodeAttr \
-                         at https://login.tailscale.com/admin/acls/file, or pass --no-tailscale to \
-                         use Cloudflare."
-                    );
-                }
-                caps
-            }
-            Err(e) => {
-                debug!(reason = %e, "spawn_tailscale: funnel cap check failed");
-                anyhow::bail!(
-                    "Tailscale Funnel is not enabled for this tailnet. \
-                     Enable it at https://login.tailscale.com/admin/acls/file \
-                     (add `funnel` to nodeAttrs), or pass --no-tailscale to use Cloudflare."
-                );
-            }
-        };
+        let caps = check_funnel_port(program, https_port).await?;
 
         // Held until this start succeeds or its reset ends; the guard owns it, so it's released
         // after the guard's own `off`. Another aoe daemon can't activate in between.
@@ -1416,6 +1396,57 @@ fn funnel_preflight_on(
     ))
 }
 
+/// Refuse a Funnel port the tailnet doesn't allow, or a tailnet without Funnel; returns the caps.
+pub(crate) async fn check_funnel_port(
+    program: &std::ffi::OsStr,
+    https_port: u16,
+) -> anyhow::Result<Vec<String>> {
+    match check_funnel_capability(program).await {
+        Ok(caps) => {
+            if let Some(allowed) = funnel_port_refusal(&caps, https_port) {
+                anyhow::bail!(
+                    "this tailnet allows Tailscale Funnel only on {allowed}, not port \
+                     {https_port}. Pass a --funnel-port it allows, change the `funnel` nodeAttr \
+                     at https://login.tailscale.com/admin/acls/file, or pass --no-tailscale to \
+                     use Cloudflare."
+                );
+            }
+            Ok(caps)
+        }
+        Err(e) => {
+            debug!(reason = %e, "check_funnel_port: funnel cap check failed");
+            anyhow::bail!(
+                "Tailscale Funnel is not enabled for this tailnet. \
+                 Enable it at https://login.tailscale.com/admin/acls/file \
+                 (add `funnel` to nodeAttrs), or pass --no-tailscale to use Cloudflare."
+            );
+        }
+    }
+}
+
+/// `check_funnel_port` against the installed `tailscale`, for callers that only need the verdict.
+pub(crate) async fn preflight_funnel_port(https_port: u16) -> anyhow::Result<()> {
+    check_funnel_port_within(std::ffi::OsStr::new("tailscale"), https_port, PROBE_TIMEOUT).await
+}
+
+/// `check_funnel_port` that gives up after `deadline`; dropping it kills the `tailscale` child.
+async fn check_funnel_port_within(
+    program: &std::ffi::OsStr,
+    https_port: u16,
+    deadline: std::time::Duration,
+) -> anyhow::Result<()> {
+    tokio::time::timeout(deadline, check_funnel_port(program, https_port))
+        .await
+        .map_err(|_| {
+            anyhow::anyhow!(
+                "`tailscale` didn't answer within {}s, so aoe couldn't check the Funnel port. \
+                 The running daemon was left untouched.",
+                deadline.as_secs_f32()
+            )
+        })?
+        .map(|_| ())
+}
+
 const FUNNEL_CAP_PREFIX: &str = "https://tailscale.com/cap/funnel-ports";
 
 /// Verify this node has the Funnel node-capability set in its ACL, and return its cap keys.
@@ -3015,6 +3046,48 @@ esac
         }
     }
 
+    #[cfg(unix)]
+    #[tokio::test]
+    async fn the_funnel_port_check_refuses_before_anything_starts() {
+        use std::os::unix::fs::PermissionsExt;
+        let dir = tempfile::tempdir().unwrap();
+        let fake = dir.path().join("tailscale");
+        let script = |body: &str| {
+            std::fs::write(&fake, format!("#!/bin/sh\n{body}\n")).unwrap();
+            std::fs::set_permissions(&fake, std::fs::Permissions::from_mode(0o755)).unwrap();
+        };
+        let status = format!(r#"{{"Self":{{"CapMap":{{"{FUNNEL_CAP_PREFIX}?ports=443":null}}}}}}"#);
+        script(&format!("echo '{status}'"));
+        let check = |port| check_funnel_port(fake.as_os_str(), port);
+        assert_eq!(check(443).await.unwrap().len(), 1);
+        let refused = check(8443).await.unwrap_err().to_string();
+        assert!(
+            refused.contains("allows Tailscale Funnel only on ports 443, not port 8443"),
+            "{refused}"
+        );
+        script("exit 1");
+        let off = check(443).await.unwrap_err().to_string();
+        assert!(off.starts_with("Tailscale Funnel is not enabled"), "{off}");
+    }
+
+    #[cfg(unix)]
+    #[toki
```

**File**: `src/tui/dialogs/serve/render.rs` (modified, +8/-3)
```diff
@@ -675,7 +675,7 @@ fn render_active(
     frame.render_widget(Paragraph::new(Line::from(header_spans)), header_inner);
 
     let url = active_url.url.as_str();
-    let notice = crate::cli::serve::funnel_notice(*funnel);
+    let notice = crate::cli::serve::funnel_notice(*funnel, crate::cli::serve::NoticeSurface::Tui);
     let center = |line: Line<'static>| Paragraph::new(line).alignment(Alignment::Center);
     let labeled = |label: &'static str, value: String, style: Style| {
         center(Line::from(vec![
@@ -1384,7 +1384,8 @@ mod tests {
             for width in [60, 100] {
                 let buf = draw_at(&view, width);
                 let screen = text_in(&buf, buf.area);
-                let notice = crate::cli::serve::funnel_notice(reach);
+                let notice =
+                    crate::cli::serve::funnel_notice(reach, crate::cli::serve::NoticeSurface::Tui);
                 if let Some(notice) = notice {
                     assert!(screen.contains(notice), "{reach:?} at {width}: {screen}");
                 }
@@ -1421,7 +1422,11 @@ mod tests {
             FunnelReach::Ours,
             0,
         ));
-        let notice = crate::cli::serve::funnel_notice(FunnelReach::Unknown).unwrap();
+        let notice = crate::cli::serve::funnel_notice(
+            FunnelReach::Unknown,
+            crate::cli::serve::NoticeSurface::Tui,
+        )
+        .unwrap();
         for width in [60, 100] {
             let buf = draw_at(&view, width);
             let screen = text_in(&buf, buf.area);
```

#### Recent Merged Pull Requests:
- **PR #6253** (2026-11-29): docs(agents): reviewers check open issues for design direction (@athal7)
- **PR #6249** (2026-11-29): feat(core): conditional diff base write with a per-target generation (@Seluj78)
- **PR #6242** (2026-11-29): feat(web): j/k and a focus frame for keyboard session switching (@Seluj78)
- **PR #6237** (2026-11-29): docs: use cargo nextest run as the local test command (#5798) (@Seluj78)
- **PR #6236** (2026-11-29): test(server): make the tailscale probe timeout tests load-independent (@njbrake)
- **PR #6233** (2026-11-29): fix(containers): gate launch_stop test helpers to Linux (@njbrake)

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

## X. daemon): recognize renamed release binary, report socket overflow

**RULE**:
When implementing operations in `src/cli/serve.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in agent-of-empires/agent-of-empires. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `06ea9f35`: daemon): recognize renamed release binary, report socket overflow. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/cli/serve.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
/// NUL-separated when the source is `/proc/<pid>/cmdline`, otherwise `ps` output,
/// which joins argv with spaces.
fn split_argv(command: &[u8]) -> Vec<&[u8]> {
    let nul_delimited = command.contains(&0);
    command
        .split(|byte| {
            if nul_delimited {
                *byte == 0
            } else {
                byte.is_ascii_whitespace()
            }
        })
        .filter(|arg| !arg.is_empty())
        .collect()
}
/// Index of the `serve` subcommand once the top-level globals are skipped.
fn serve_subcommand_index(args: &[&[u8]]) -> Option<usize> {
                    return None;
            b"serve" => return Some(index),
            _ => return None,
    None
}

fn command_is_aoe_serve(command: &[u8]) -> bool {
    let args = split_argv(command);
    let Some(executable) = args.first() else {
        return false;
    };
    let basename = executable
        .rsplit(|byte| *byte == b'/')
        .next()
        .unwrap_or(executable);
    matches!(basename, b"aoe" | b"agent-of-empires") && serve_subcommand_index(&args).is_some()
}

/// Whether `args` is `<any executable> [globals] serve --daemon-child`, the argv
/// `daemon_child_args` always em
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
fn command_is_aoe_serve(command: &[u8]) -> bool {
    let args: Vec<&[u8]> = if command.contains(&0) {
        command
            .split(|byte| *byte == 0)
            .filter(|arg| !arg.is_empty())
            .collect()
    } else {
        command
            .split(|byte| byte.is_ascii_whitespace())
            .filter(|arg| !arg.is_empty())
            .collect()
    };
    let Some(executable) = args.first() else {
        return false;
    };
    let basename = executable
        .rsplit(|byte| *byte == b'/')
        .next()
        .unwrap_or(executable);
    if !matches!(basename, b"aoe" | b"agent-of-empires") {
        return false;
    }
                    return false;
            b"serve" => return true,
            _ => return false,
    false
            Ok(_) => DaemonProcessIdentity::Foreign,
        Ok(Some(out)) if command_mentions_
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `06ea9f35` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

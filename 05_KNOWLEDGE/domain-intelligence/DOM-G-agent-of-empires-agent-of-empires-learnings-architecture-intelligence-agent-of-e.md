# Domain G — Architecture Intelligence: Architecture Intelligence: agent-of-empires-agent-of-empires-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "agent-of-empires-agent-of-empires-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-05T22:54:30.286Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-agent-of-empires-agent-of-empires-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [agent-of-empires-agent-of-empires-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-05T22:54:30.286Z`  
> **Learning ID**: `LEARN-EVO-agent-of-empires-agent-of-empires-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), D (Research & Knowledge Intelligence), L (Deployment & Operations Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), F (Design Intelligence)
- **Confidence Rating**: 52%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from agent-of-empires-agent-of-empires-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/agent-of-empires-agent-of-empires-learnings.md`  
> **Source**: github ([https://github.com/agent-of-empires/agent-of-empires](https://github.com/agent-of-empires/agent-of-empires))  
> **Source Version**: `d0293b49`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-05T22:54:09.261Z  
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
> **Harvest Timestamp**: 2026-12-05T22:54:09.253Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `agent-of-empires/agent-of-empires`
- **Description**: Manage multiple Claude Code, OpenCode agents from either TUI or Web for easy access on mobile. Also supports Mistral Vibe, Codex CLI, Gemini CLI, Pi.dev, Copilot CLI, Factory Droid Coding.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 5284 stars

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
import { z } from "zod";
import { appendTurn, createTranscript, loadTranscript } from "./transcript.ts";
import { toolCallMeta } from "./aoeMeta.ts";
import { classifyKind } from "./toolKind.ts";
import { createAgentStream } from "./transport.ts";
import { DEFAULT_MODEL, pickModel } from "./model.ts";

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
      protocolVersion: params.protocolVersion ?? acp.PROTOCOL_VERSION,
      agentCapabilities: {
        loadSession: Boolean(process.env.AOE_ARTIFACT_DIR),
        promptCapabilities: {
          image: false,
          audio: false,
        },
      },
    }))
    .onRequest("authenticate", () => ({}))
    .onRequest("session/new", async () => {
      const sessionId = randomHexId();
      const artifactDir = process.env.AOE_ARTIFACT_DIR;
      // Best-effort: a non-writable artifact dir must not block the clear.
      // The session runs ephemerally; a later load of a missing transcript
      // resets context rather than replaying another session's history.
      if (artifactDir) {
        try {
          await createTranscript(artifactDir, sessionId);
        } catch (err) {
          process.stderr.write(
            
```

### Core Architecture Module: `acp-worker/aoe-agent/src/model.ts`
```
/**
 * Provider selection for `AOE_AGENT_MODEL`.
 *
 * `openai-compatible:<vendor>/<model>` addresses an OpenAI-compatible
 * gateway: the part after the prefix is the request's `model`, unchanged.
 * Every other id keeps the mapping it had before extraction (bare
 * `claude-`/`gpt-`/`gemini-` prefixes, `anthropic:`/`openai:`/`google:`
 * tags, and Anthropic for anything unrecognised), so no existing id starts
 * routing somewhere new.
 */

import { anthropic } from "@ai-sdk/anthropic";
import { google } from "@ai-sdk/google";
import { openai } from "@ai-sdk/openai";
import { createOpenAICompatible } from "@ai-sdk/openai-compatible";

export const DEFAULT_MODEL = "claude-opus-4-7";

/** `AOE_AGENT_MODEL` prefix that selects an OpenAI-compatible gateway. */
export const GATEWAY_PREFIX = "openai-compatible:";

/** Otari is the gateway AoE ships a default for; `OTARI_BASE_URL` overrides it. */
export const DEFAULT_GATEWAY_BASE_URL = "https://api.otari.ai/api/v1";

export type ModelRoute = {
  provider: "anthropic" | "openai" | "google" | "openai-compatible";
  modelId: string;
};

type Env = Record<string, string | undefined>;

const PREFIXED_PROVIDERS = [
  { bare: "claude-", tag: "anthropic:", provider: "anthropic" },
  { bare: "gpt-", tag: "openai:", provider: "openai" },
  { bare: "gemini-", tag: "google:", provider: "google" },
] as const;

export function resolveModelRoute(modelId: string): ModelRoute {
  if (modelId.startsWith(GATEWAY_PREFIX)) {
    const gatewayModelId = modelId.slice(GATEWAY_PREFIX.length);
    if (!gatewayModelId) {
      throw new Error(
        `AOE_AGENT_MODEL=${GATEWAY_PREFIX} needs a gateway model id, ` +
          `for example ${GATEWAY_PREFIX}anthropic/claude-fable-5`,
      );
    }
    return { provider: "openai-compatible", modelId: gatewayModelId };
  }
  for (const { bare, tag, provider } of PREFIXED_PROVIDERS) {
    if (modelId.startsWith(tag)) {
      return { provider, modelId: modelId.slice(tag.length) };
    }
    if (modelId.startsWith(bare)) {
      return { provider, modelId };
    }
  }
  return { provider: "anthropic", modelId };
}

/** A gateway endpoint and the key that authenticates it. */
export type Gateway = {
  baseUrl: string;
  apiKey: string | undefined;
  /** The variable a missing key is reported against. */
  keyVar: string;
};

function trimmed(value: string | undefined): string | undefined {
  return value?.trim() || undefined;
}

/**
 * The gateway this host configured, endpoint and key from the same pair. A pair
 * counts only when its key is set, which is the rule `aoe setup` detects by: an
 * `OTARI_BASE_URL` beside a complete OpenAI pair belongs to the pair, not to
 * Otari. With no key at all, the Otari endpoint stays whatever `OTARI_BASE_URL`
 * says and the missing key is reported.
 */
export function gateway(env: Env = process.env): Gateway {
  const otariBase = trimmed(env.OTARI_BASE_URL)?.replace(/\/+$/, "");
  const otariKey = trimmed(env.OTARI_API_KEY);
  if (otariKey) {
    return {
      baseUrl: otariBase ?? DEFAULT_GATEWAY_BASE_URL,
      apiKey: otariKey,
      keyVar: "OTARI_API_KEY",
    };
  }
  const openaiBase = trimmed(env.OPENAI_BASE_URL)?.replace(/\/+$/, "");
  const openaiKey = trimmed(env.OPENAI_API_KEY);
  if (openaiBase && openaiKey) {
    return {
      baseUrl: openaiBase,
      apiKey: openaiKey,
      keyVar: "OPENAI_API_KEY",
    };
  }
  return {
    baseUrl: otariBase ?? DEFAULT_GATEWAY_BASE_URL,
    apiKey: undefined,
    keyVar: "OTARI_API_KEY",
  };
}

/** Gateway endpoint alone, for messages. */
export function gatewayBaseUrl(env: Env = process.env): string {
  return gateway(env).baseUrl;
}

export function pickModel(modelId: string, env: Env = process.env) {
  const route = resolveModelRoute(modelId);
  switch (route.provider) {
    case "anthropic":
      return anthropic(route.modelId);
    case "openai":
      return openai(route.modelId);
    case "google":
      return google(route.modelId);
    case "openai-compatible": {
      const { baseUrl, apiKey, keyVar } = gateway(env);
      if (!apiKey) {
        process.stderr.write(
          `[aoe-agent] ${keyVar} is not set; requests to ${baseUrl} will be unauthenticated\n`,
        );
      }
      return createOpenAICompatible({
        name: "openai-compatible",
        baseURL: baseUrl,
        apiKey,
      })(route.modelId);
    }
  }
}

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

use crate::acp::state::{Event, TurnIdentity};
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
use crate::acp::acp_client::errors::AcpError;
use crate::acp::acp_client::lifecycle::LifecycleEnvelope;
use crate::acp::acp_client::rate_limit::take_rate_limit_from_captured_rejection;
use crate::acp::acp_client::reset::{
    await_reset_request, ResetRequestError, ResetSessionOutcome, SESSION_RESET_IN_TASK_TIMEOUT,
};
use crate::acp::acp_client::session_identity::ordered_session_request;
use crate::acp::acp_client::turns::CancelOutcome;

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

/// A named cancel whose control write failed: the turn is still live, so the
/// caller is told the worker is not ready, never that the turn is gone.
pub(super) fn control_write_failed(error: &agent_client_protocol::Error) -> AcpError {
    warn!(target: "acp.protocol", %error, "named session/cancel was not written to the runner");
    AcpError::NotRunning
}

impl Session {
    pub(super) async fn send_cancel(&self) -> Result<(), agent_client_protocol::Error> {
        self.send_cancel_checked(false).await
    }

    /// A cancel naming a turn must not report `Requested` for a frame the
    /// runner never got, so its failed control write is an error. An
    /// unconditional cancel ignores it.
    pub(super) async fn send_cancel_for(
        &self,
        expect: Option<TurnIdentity>,
    ) -> Result<(), agent_client_protocol::Error> {
        self.send_cancel_checked(expect.is_some()).await
    }

    async fn send_cancel_checked(&self, strict: bool) -> Result<(), agent_client_protocol::Error> {
        #[cfg(test)]
        let _gate = self.shared.cancel_send_gate.read().await;
        match self.control.as_ref() {
            Some(control) => match control.cancel().await {
                Err(e) if strict => Err(acp_internal_error(e.to_string())),
                _ => Ok(()),
            },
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
                        let owner = shared.turns.current();
                        if shared.prompt_in_flight.swap(false, Ordering::Relaxed)
                            && shared.terminal_claim.claim()
                        {
                            self.stand_down_idle_completion();
                            *shared.cancel_deadline.lock().unwrap() = None;
                            shared.publish_terminal(owner, "agent_unresponsive".into(), vec![]).await;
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
                Some(ClientCmd::Cancel { expect, respond_to }) => {
                    // A claimed terminal is already being published, so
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


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #6591** (2026-12-05): **Playwright mocked: plan modal test leaves diff/file request unmocked**
  *Symptoms*: ### What happened?  `web/tests/acp-plan-modal.spec.ts:141` fails when clicking `PLAN.md` with an approval pending. The mocked test harness rejects `GET /api/sessions/sess-1/diff/file` as unmocked, including after a retry.  - [First merge-group failure](https://github.com/agent-of-empires/agent-of-empires/actions/runs/47452157897/job/145456416292) - [Same failure on main](https://github.com/agent-of-empires/agent-of-empires/actions/runs/47455620470/job/145468205750) - [Passing second merge-group run](https://github.com/agent-of-empires/agent-of-empires/actions/runs/47453936275/job/145462490976)  The `web/` tree and `tests.yml` were unchanged by #6580. The cause of the variation is not established.  ### Expected  Opening the plan file should exercise the file viewer without leaking an unmocked API request. Preserve the assertions that the modal closes and approval stays pending.  ### AI usage  Codex assisted with CI evidence and drafting. 

- **Issue #6508** (2026-12-03): **Update status: report a command that updates AoE while update checks are off**
  *Symptoms*: Drafted with Claude Opus 5.5 via a conversation with klubrake.  ## What happens  With `update_check_mode = "off"`, `GET /api/system/update-status` reports `install_method: "unknown"` and `update_command: "aoe update"`. But with checks off, `aoe update` reports "You're on vX (latest). Nothing to do." and exits 0, so the command the Daemon names does nothing.  No banner shows while checks are off, so the Update banner never offers that command. The Structured view's startup error screen does: a newer adapter's only fix is updating AoE (#6320). #6320 works around it in the dashboard by listing every install method's command when the status says checks are off. The Daemon knows the install method and could name the one command that works.  ## Why  Line numbers are on main at 63113186d.  - `get_update_status` (`src/server/api/system.rs`) returns early while checks are off and skips `install_kind()` on purpose ("No banner shows, so don't shell out to `brew`"). So it reports `InstallKind::Unknown`, whose `update_command()` is `aoe update` (`src/update/install.rs:590`). - `aoe update` with no flags runs `check_for_update_with_nightly`. With checks off, `check()` (`src/update/mod.rs:140`) returns `available: false`, and `run` (`src/cli/update.rs`) prints "Nothing to do". - An explicit channel skips the check: `aoe update --channel stable` resolves the release with `resolve_target` (`src/update/mod.rs:298`), which never reads the mode. That only works for install-script (tarball) insta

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

### Incident Patch 1: `d6ce4ade` (2026-12-04)
**Commit Message**: fix(session): stop a sandboxed Claude resuming a conversation id its container never wrote (#6059)

* fix(hooks): publish a sandboxed launch's session id under its source leaf

A sandboxed Claude launch with an active execution reads only
`session_id.<launch id>`, but the container's SessionStart writer always
wrote `session_id`, so AoE never learned a `/clear` or `/resume` made inside
the container. The writer now names the same leaf as the host writer and
refuses a malformed source, and the status guard reads it for both targets.

Refs #5960

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

* fix(session): launch a sandboxed Claude fresh when its store lacks the id

A sandboxed launch always resumed the stored Claude id, even when the
container's store held no transcript for it, so Claude exited on a missing
conversation. When the store is a host directory, AoE now checks it under
the container's cwd, as it already does on the host, and pins the id with
`--session-id` instead. A store not on the host keeps resuming.

Refs #5960

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

* fix(session): confirm a reserved sandboxed Claude id under the container cwd

A reserved Claude 

**File**: `docs/guides/session-resume.md` (modified, +1/-1)
```diff
@@ -113,7 +113,7 @@ Pi/OMP transcript rebinding is host-only. For other agents that support sandboxe
 
 This records an assertion about the intended native target, separately from any observed conversation. The pin is sticky. If the execution context changes, restore it or explicitly rebind the intended conversation before retrying. Legacy IDs and IDs from old unqualified publishers remain unknown after migration; current configuration does not relabel them.
 
-When a launch requests resume, AoE preserves an unknown stored ID and attempts it only when native execution resolves. A qualified capture can establish its binding. If the native resume probe fails, AoE preserves the ID, records a durable failure marker, and returns `resume_failed` without starting fresh in that call.
+When a launch requests resume, AoE preserves an unknown stored ID and attempts it only when native execution resolves. A qualified capture can establish its binding. If the native resume probe fails, AoE preserves the ID, records a durable failure marker, and returns `resume_failed` without starting fresh in that call. The probe watches a host resume for about 2 seconds. A sandboxed resume of an agent whose detection can read idle from the screen, by a manifest rule other than its hook or title, is watched for up to 10 seconds, until the screen reads idle, because the agent starts inside the container after `docker exec` does. Other sandboxed agents get the host's probe.
 
 Same-ID observations, including binding qualification and OMP launch confirmation, preserve the durable failure marker. Capturing a different ID clears it; an explicit `set-session-id` assertion or a successful launch can also clear it.
 
```

**File**: `src/hooks/command.rs` (modified, +43/-39)
```diff
@@ -81,14 +81,10 @@ pub(crate) fn status_command_for_event(
 /// sidecar is trustworthy because `aoe __extract-session-id` refuses daemon workers. A missing or
 /// malformed sidecar keeps the write, and so does a payload that is not compact JSON, which Claude
 /// emits.
-fn session_binding_guard(target: HookInstallTarget) -> String {
-    // Host launches publish `session_id.<AOE_SESSION_SOURCE>`; the sandbox writer has no source.
-    let leaf = match target {
-        HookInstallTarget::Host => {
-            "L=session_id; [ -z \"${AOE_SESSION_SOURCE:-}\" ] || L=\"session_id.$AOE_SESSION_SOURCE\"; "
-        }
-        HookInstallTarget::Sandbox => "L=session_id; ",
-    };
+fn session_binding_guard() -> String {
+    // Both writers publish `session_id.<AOE_SESSION_SOURCE>` when the launch has a source.
+    let leaf =
+        "L=session_id; [ -z \"${AOE_SESSION_SOURCE:-}\" ] || L=\"session_id.$AOE_SESSION_SOURCE\"; ";
     // The sidecar must pass the writer's own checks, else it is ignored like a missing one.
     format!(
         "SID=; {leaf}\
@@ -113,7 +109,7 @@ fn status_command_with_base(
         ""
     };
     let guard = if bound {
-        session_binding_guard(target)
+        session_binding_guard()
     } else {
         String::new()
     };
@@ -272,7 +268,12 @@ fn hook_command_session_id_sandbox(
          SID=$(jq -r '\\''{selector}'\\'' 2>/dev/null); \
          case \"$SID\" in \"\"|-*|*[!0-9a-zA-Z._-]*) exit 0 ;; esac; \
          [ \"${{#SID}}\" -le 256 ] || exit 0; \
-         printf \"%s\" \"$SID\" > \"$D/.session_id.$$.tmp\" 2>/dev/null && mv \"$D/.session_id.$$.tmp\" \"$D/session_id\" 2>/dev/null; \
+         L=session_id; \
+         if [ -n \"${{AOE_SESSION_SOURCE+x}}\" ]; then \
+         case \"$AOE_SESSION_SOURCE\" in ????????-????-????-????-????????????) ;; *) exit 0 ;; esac; \
+         case \"$AOE_SESSION_SOURCE\" in *[!0-9a-f-]*) exit 0 ;; esac; \
+         L=\"session_id.$AOE_SESSION_SOURCE\"; fi; \
+         printf \"%s\" \"$SID\" > \"$D/.session_id.$$.tmp\" 2>/dev/null && mv \"$D/.session_id.$$.tmp\" \"$D/$L\" 2>/dev/null; \
          exit 0 # {AOE_HOOK_MARKER}'"
     )
 }
@@ -778,9 +779,9 @@ mod tests {
         }
     }
 
-    /// A host launch publishes `session_id.<AOE_SESSION_SOURCE>`, so the guard must read that leaf.
+    /// A launch with a source publishes `session_id.<AOE_SESSION_SOURCE>`, so the guard must read that leaf.
     #[test]
-    fn bound_host_status_command_reads_the_source_qualified_sidecar() {
+    fn bound_status_command_reads_the_source_qualified_sidecar() {
         let source = "6f1c2d3e-4a5b-4c6d-8e7f-0a1b2c3d4e5f";
         let own = "aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee";
         let foreign = "11111111-2222-3333-4444-555555555555";
@@ -798,19 +799,18 @@ mod tests {
             (None, "session_id".to_string(), foreign, "idle"),
             (Some("../x"), "session_id".to_string(), foreign, "running"),
         ];
-        for (env, leaf, id, want) in cases {
+        let targets = [HookInstallTarget::Host, HookInstallTarget::Sandbox];
+        for ((env, leaf, id, want), target) in cases
+            .into_iter()
+            .flat_map(|case| targets.map(|target| (case.clone(), target)))
+        {
             let tmp = TempDir::new().unwrap();
             let base = tight_dir(&tmp.path().join("aoe-hooks"));
             let inst = tight_dir(&base.join("bound"));
             std::fs::write(inst.join("status"), "idle").unwrap();
             std::fs::write(inst.join(&leaf), own).unwrap();
-            let cmd = status_command_with_base(
-                "running",
-                &[],
-                true,
-                base.to_str().unwrap(),
-                HookInstallTarget::Host,
-            );
+            let cmd =
+                status_command_with_base("running", &[], true, base.to_str().unwrap(), target);
             let payload = format!(r#"{{"session_id":"{id}"}}"#);
             run_hook("sh", &cmd, "bound", &payload, |c| {
                 if let Some(env) = env {
@@ -820,7 +820,7 @@ mod tests {
             assert_eq!(
                 std::fs::read_to_string(inst.join("status")).unwrap(),
                 want,
-                "{env:?} {leaf} {id}"
+                "{target:?} {env:?} {leaf} {id}"
             );
         }
     }
@@ -881,39 +881,43 @@ mod tests {
             let got = std::fs::read_to_string(tmp.path().join("sid/session_id")).ok();
             assert_eq!(got.as_deref(), want, "{payload}");
         }
-    }
 
-    /// A restart's container stop reads `AOE_SESSION_SOURCE` as a launch's marker; the sandbox
-    /// writer must keep writing the plain leaf whether or not the marker is set.
-    #[test]
-    fn sandbox_session_id_command_writes_the_plain_leaf_whatever_the_session_source() {
-        if !jq_available() {
-            return;
-        }
-        let uuid = "aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee";
-        let payload = format!(r#"{{"session_id":"{uuid}"}}"#);
-        for s
```

**File**: `src/server/reload.rs` (modified, +1/-0)
```diff
@@ -3696,6 +3696,7 @@ mod tests {
                 },
                 capture: None,
                 container: None,
+                container_cwd: None,
             })
         };
         let mut mergers: Vec<fn(Instance, Instance) -> Instance> = vec![|prior, mut fresh| {
```

**File**: `src/server/session_identity.rs` (modified, +1/-0)
```diff
@@ -813,6 +813,7 @@ mod tests {
                 },
                 capture: None,
                 container: None,
+                container_cwd: None,
             })
         };
         let mut live = Instance::new("swapped", "/tmp/swapped");
```

**File**: `src/session/capture/claude.rs` (modified, +75/-6)
```diff
@@ -118,15 +118,50 @@ pub(crate) fn claude_host_transcript_confirmed_absent(
     host_env: &[String],
     declared_config_dir: Option<&Path>,
 ) -> bool {
-    let Ok(claude_home) = claude_home_for_host_environment(declared_config_dir, host_env) else {
-        return false;
-    };
+    claude_host_transcript_lookup(project_path, session_id, host_env, declared_config_dir)
+        == Some(false)
+}
+
+/// [`claude_transcript_lookup_in`] in the store the host launch resolves; `None` when Claude's
+/// home doesn't resolve.
+pub(crate) fn claude_host_transcript_lookup(
+    project_path: &str,
+    session_id: &str,
+    host_env: &[String],
+    declared_config_dir: Option<&Path>,
+) -> Option<bool> {
+    let claude_home = claude_home_for_host_environment(declared_config_dir, host_env).ok()?;
     let canonical = canonicalize_or_raw(project_path);
-    let transcript = claude_home
+    claude_transcript_lookup_in(&claude_home, &canonical.to_string_lossy(), session_id)
+}
+
+/// [`claude_host_transcript_confirmed_absent`] for a known store and the cwd as the agent sees it,
+/// which for a container is not a host path and so is not canonicalized here.
+pub(crate) fn claude_transcript_confirmed_absent_in(
+    store: &Path,
+    agent_cwd: &str,
+    session_id: &str,
+) -> bool {
+    claude_transcript_lookup_in(store, agent_cwd, session_id) == Some(false)
+}
+
+/// Whether `<store>/projects/<cwd>/<id>.jsonl` is a file. Only a lookup that reports it missing
+/// is `Some(false)`; one that can't tell (permissions, I/O, a link loop) is `None`, so neither a
+/// fresh launch nor a confirmation rests on it.
+pub(crate) fn claude_transcript_lookup_in(
+    store: &Path,
+    agent_cwd: &str,
+    session_id: &str,
+) -> Option<bool> {
+    let path = store
         .join("projects")
-        .join(encode_claude_project_path(&canonical.to_string_lossy()))
+        .join(encode_claude_project_path(agent_cwd))
         .join(format!("{session_id}.jsonl"));
-    !transcript.is_file()
+    match std::fs::metadata(path) {
+        Ok(metadata) => Some(metadata.is_file()),
+        Err(error) if error.kind() == std::io::ErrorKind::NotFound => Some(false),
+        Err(_) => None,
+    }
 }
 
 #[cfg(test)]
@@ -148,6 +183,40 @@ mod tests {
         }
     }
 
+    /// Only a lookup that reports the transcript missing is absence; one that can't tell, here a
+    /// project dir linked to itself, is neither absent nor present.
+    #[test]
+    fn transcript_lookup_reads_only_not_found_as_absent() {
+        let store = tempfile::tempdir().unwrap();
+        let sid = "11111111-2222-4333-8444-555555555555";
+        let dir = |cwd: &str| {
+            store
+                .path()
+                .join("projects")
+                .join(encode_claude_project_path(cwd))
+        };
+        std::fs::create_dir_all(dir("/present")).unwrap();
+        std::fs::write(dir("/present").join(format!("{sid}.jsonl")), "x\n").unwrap();
+        std::os::unix::fs::symlink(dir("/loop"), dir("/loop")).unwrap();
+        // (case, agent cwd, lookup)
+        for (case, cwd, want) in [
+            ("present", "/present", Some(true)),
+            ("missing", "/missing", Some(false)),
+            ("loop", "/loop", None),
+        ] {
+            assert_eq!(
+                claude_transcript_lookup_in(store.path(), cwd, sid),
+                want,
+                "{case}"
+            );
+            assert_eq!(
+                claude_transcript_confirmed_absent_in(store.path(), cwd, sid),
+                want == Some(false),
+                "{case}"
+            );
+        }
+    }
+
     /// Absence is existence-only (an hour-old transcript still counts), and a declared
     /// `session.agent_config_dir` wins over the host environment: the wrappers it exists for export
     /// `CLAUDE_CONFIG_DIR` themselves after launch, so probing the environment's directory would
```

**File**: `src/session/capture/mod.rs` (modified, +3/-1)
```diff
@@ -24,7 +24,9 @@ pub(crate) use claude::encode_claude_project_path;
 pub(crate) use claude::exports_claude_store;
 pub(crate) use claude::{
     claude_home_for_host_environment, claude_host_transcript_confirmed_absent,
-    is_default_claude_store, is_explicit_claude_store_route, ClaudeStorePin,
+    claude_host_transcript_lookup, claude_transcript_confirmed_absent_in,
+    claude_transcript_lookup_in, is_default_claude_store, is_explicit_claude_store_route,
+    ClaudeStorePin,
 };
 #[cfg(test)]
 pub(crate) use codex::with_codex_admission_scan_limit;
```

**File**: `src/session/capture/pi.rs` (modified, +1/-0)
```diff
@@ -398,6 +398,7 @@ mod tests {
                 root: canonical_root.clone(),
             }),
             container: None,
+            container_cwd: None,
         };
         crate::hooks::write_session_id_via_guard(&inst.id, current, Some(launch)).unwrap();
         let scoped = pi_sidecar_poll_fn(inst.id.clone(), source, Some(active.clone()));
```

**File**: `src/session/instance/accessors.rs` (modified, +1/-0)
```diff
@@ -1391,6 +1391,7 @@ replies = true
             },
             capture: None,
             container: None,
+            container_cwd: None,
         });
 
         let (capture, context) = instance
```

---

### Incident Patch 2: `fe55d8f6` (2026-12-05)
**Commit Message**: fix(ci): separate approval waits from run failures (#6580)

* fix(ci): separate approval waits from run failures

Keep the native required check blocking while reserving workflow
failures for errors and other policy blockers.

Refs #6575

* fix(ci): finish guard checkout before evaluation

Remove the checkout post hook so cleanup cannot fail after an
approval-only verdict has suppressed the workflow failure.

**File**: `.github/scripts/self-merge-guard.cjs` (modified, +4/-6)
```diff
@@ -129,11 +129,6 @@ function evaluate({ author, title, labels, headSha, reviews, comments, writers,
   return failures;
 }
 
-// Names the failure for what it is when only a code-owner approval is missing.
-const headline = failures => (failures.every(f => f.includes(NEEDS_APPROVAL))
-  ? 'Waiting for code-owner approval'
-  : `${CHECK_NAME} not satisfied`);
-
 // The ref names one PR; each queue entry gets its own merge group and run.
 function queuedPr(headRef) {
   const match = /^(?:refs\/heads\/)?gh-readonly-queue\/.+\/pr-([1-9]\d*)-[0-9a-f]{40}$/.exec(headRef ?? '');
@@ -243,7 +238,10 @@ async function run({ github, context, core, codeowners = readCodeowners() }) {
   if (!lane && !failures.length) {
     core.info(`PR #${number} is not in the self-merge lane; ordinary review rules apply.`);
   } else if (failures.length) {
-    core.setFailed(`${headline(failures)}:\n- ${failures.join('\n- ')}`);
+    const waiting = failures.every(f => f.includes(NEEDS_APPROVAL));
+    if (waiting) core.setOutput('approval_only', 'true');
+    const headline = waiting ? 'Waiting for code-owner approval' : `${CHECK_NAME} not satisfied`;
+    core.setFailed(`${headline}:\n- ${failures.join('\n- ')}`);
   } else {
     core.info(`${CHECK_NAME} satisfied.`);
   }
```

**File**: `.github/scripts/self-merge-guard.test.cjs` (modified, +29/-9)
```diff
@@ -166,23 +166,33 @@ test('run gathers live facts', async () => {
     { name: 'queued approval on PR head, not group sha', eventName: 'merge_group', labels: [], ...approved, fails: null },
     { name: 'unlabeled self-merger PR', labels: [], reviews: [], fails: null, info: /not in the self-merge lane/ },
     { name: 'queued non-lane by the self-merger without approval', eventName: 'merge_group', actor: 'Seluj78',
-      author: 'someone', fails: /^Waiting for code-owner approval:\n- needs a code-owner approval/ },
+      author: 'someone', waits: true, fails: /^Waiting for code-owner approval:\n- needs a code-owner approval/ },
     { name: 'workflow change waits for approval', author: 'someone',
-      files: [{ filename: '.github/workflows/ci.yml' }], fails: /^Waiting for code-owner approval:/ },
+      files: [{ filename: '.github/workflows/ci.yml' }], waits: true, fails: /^Waiting for code-owner approval:/ },
     { name: 'protected lane path waits for approval', files: [{ filename: 'Cargo.toml' }],
-      fails: /^Waiting for code-owner approval:\n- Cargo.toml belongs to the supply chain/ },
+      waits: true, fails: /^Waiting for code-owner approval:\n- Cargo.toml belongs to the supply chain/ },
     { name: 'workflow change with an unresolved thread is not only waiting',
       files: [{ filename: '.github/workflows/ci.yml' }], threads: [[{ isResolved: false }]],
       fails: /^Self-merge guard not satisfied:/ },
     { name: 'truncated non-lane file list waits for approval', author: 'someone', changedFiles: 2,
-      fails: /^Waiting for code-owner approval:\n- only 1 of 2 changed files could be listed/ },
+      waits: true, fails: /^Waiting for code-owner approval:\n- only 1 of 2 changed files could be listed/ },
     { name: 'unparseable queue ref', eventName: 'merge_group', headRef: 'refs/heads/main', fails: /Unrecognized/ },
     { name: 'other author without approval', author: 'someone', fails: null, info: /not in the self-merge lane/ },
     { name: 'other author with approval', author: 'someone', ...approved, fails: null },
+    { name: 'approved workflow change passes', author: 'someone', ...approved,
+      files: [{ filename: '.github/workflows/ci.yml' }], fails: null },
+    { name: 'dismissed approval on the same head waits', author: 'someone',
+      reviews: [review('alice', 'DISMISSED')], files: [{ filename: '.github/workflows/ci.yml' }],
+      waits: true, fails: /^Waiting for code-owner approval:/ },
+    { name: 'approval on the previous head waits', author: 'someone', ...approved,
+      reviews: [review('alice', 'APPROVED', old)], files: [{ filename: '.github/workflows/ci.yml' }],
+      waits: true, fails: /^Waiting for code-owner approval:/ },
+    { name: 'cannot verify reviewer permissions', ...approved, permissionError: true },
     { name: 'writer approval', ...approved, fails: null },
     { name: 'reader approval', ...approved, permission: 'read', fails: /coderabbitai/ },
-    { name: 'renamed out of a protected path', files: [{ filename: 'src/x.rs', previous_filename: 'Cargo.toml' }], fails: /Cargo.toml/ },
-    { name: 'file list shorter than changed_files', changedFiles: 2, fails: /only 1 of 2/ },
+    { name: 'renamed out of a protected path', files: [{ filename: 'src/x.rs', previous_filename: 'Cargo.toml' }],
+      waits: true, fails: /Cargo.toml/ },
+    { name: 'file list shorter than changed_files', changedFiles: 2, waits: true, fails: /only 1 of 2/ },
     { name: 'resolved threads', threads: [[{ isResolved: true }], []], fails: null },
     { name: 'unresolved on page 2', threads: [[{ isResolved: true }], [{ isResolved: false }]], fails: /1 review thread/ },
     { name: 'bot-edited coderabbit summary', reviews: [], summaries: [coderabbitNode('coderabbitai')], fails: null },
@@ -199,8 +209,10 @@ test('run gathers live facts', async () => {
   for (const { name, eventName = 'pull_request_target', actor, headRef = queueRef, author = 'Seluj78', title = 'fix: x',
     labels = ['self-merge'],
     reviews = bots, summaries = [], decision = 'REVIEW_REQUIRED', permission = 'write', threads = [[]],
-    files = [{ filename: 'src/main.rs' }], changedFiles = files.length, fails, info } of cases) {
+    files = [{ filename: 'src/main.rs' }], changedFiles = files.length, fails, info, waits = false,
+    permissionError = false } of cases) {
     let message = null;
+    const outputs = new Map();
     let note = '';
     const pages = [...threads];
     const github = {
@@ -211,7 +223,10 @@ test('run gathers live facts', async () => {
           listReviews: () => {},
           listFiles: () => {},
         },
-        repos: { getCollaboratorPermissionLevel: async () => ({ data: { permission, role_name: permission } }) },
+        repos: { getCollaboratorPermissionLevel: async () => {
+          if (permissionError) throw new Error('Forbidden');
+          return { data: { permission, role_name: permission } };
+        } },
       },
       paginate: async fn =>
```

**File**: `.github/workflows/actions.lock` (modified, +0/-1)
```diff
@@ -103,7 +103,6 @@ workflows:
         - 'actions/checkout@v7.0.1'
         - 'actions/github-script@v9.0.0'
     '.github/workflows/self-merge-guard.yml':
-        - 'actions/checkout@v7.0.1'
         - 'actions/github-script@v9.0.0'
     '.github/workflows/tessl.yml':
         - 'actions/checkout@v7.0.1'
```

**File**: `.github/workflows/self-merge-guard.yml` (modified, +29/-8)
```diff
@@ -24,18 +24,39 @@ jobs:
   guard:
     name: Self-merge guard
     runs-on: ubuntu-latest
+    # Keep the required job check red. Only the reporter fails the run.
+    continue-on-error: true
     timeout-minutes: 5
+    outputs:
+      report_failure: >-
+        ${{ job.status != 'success' &&
+            (steps.evaluate.conclusion != 'failure' || steps.evaluate.outputs.approval_only != 'true') }}
     steps:
-      - uses: actions/checkout@v7.0.1
-        with:
-          ref: ${{ github.event.merge_group.base_sha || github.event.pull_request.base.ref }}
-          persist-credentials: false
-          sparse-checkout-cone-mode: false
-          sparse-checkout: |
-            /.github/scripts/
-            /.github/CODEOWNERS
+      # Finish fetching trusted inputs before the verdict; no checkout post hook.
+      - name: Fetch guard from the base
+        env:
+          BASE_REF: ${{ github.event.merge_group.base_sha || format('refs/heads/{0}', github.event.pull_request.base.ref) }}
+        run: |
+          git init --quiet
+          git remote add origin "$GITHUB_SERVER_URL/$GITHUB_REPOSITORY"
+          git sparse-checkout set --no-cone '/.github/scripts/' '/.github/CODEOWNERS'
+          git fetch --no-tags --depth=1 --filter=blob:none origin "$BASE_REF"
+          git checkout --quiet --detach FETCH_HEAD
       - uses: actions/github-script@v9.0.0
+        id: evaluate
         with:
           script: |
             const guard = require('./.github/scripts/self-merge-guard.cjs');
             await guard({ github, context, core });
+
+  report-failure:
+    name: Report self-merge guard failure
+    needs: guard
+    if: ${{ !cancelled() && needs.guard.outputs.report_failure != 'false' }}
+    runs-on: ubuntu-latest
+    timeout-minutes: 1
+    permissions: {}
+    steps:
+      - run: |
+          echo "::error::See the Self-merge guard job for the failure."
+          exit 1
```

**File**: `MAINTAINERS.md` (modified, +2/-0)
```diff
@@ -41,6 +41,8 @@ the workflow files of the merge-group commit, PR edits included, so only the
 PR-level check, which runs the default branch's workflow, cannot be rewritten
 by the PR it checks. An unlabeled PR that @Seluj78 enqueues passes at PR level,
 and the merge queue rejects it without that approval.
+When missing approval is the only blocker, the required check stays red
+without failing the Actions run.
 
 Resolving a thread fires no event, so after resolving the last one, run the
 `Self-merge guard rerun` workflow by hand on `main` (other branches skip it):
```

---

### Incident Patch 3: `d99e0a61` (2026-12-04)
**Commit Message**: feat(acp): make the Otari quickstart the default structured path (#5935)

* feat(acp): make the Otari quickstart the default structured path

A fresh install can now reach a working structured session without hand-editing
configuration: `aoe setup` and the first-run wizard default to the bundled
`aoe-agent`, install it with consent, and point an account-less user at Otari
instead of blocking.

- aoe-agent: extract model selection to src/model.ts and route
  `openai-compatible:<vendor>/<model>` at OTARI_BASE_URL (default
  https://api.otari.ai/api/v1) with OTARI_API_KEY. Existing provider forms are
  unchanged.
- A fresh `aoe acp doctor --fix` install was unloadable because BUNDLED_ADAPTERS
  omitted src/aoeMeta.ts and src/model.ts; both are listed now, and a test walks
  every relative import from each in-tree adapter entry.
- `aoe setup [--quick] [--install-adapter] [--agent]` and a Structured view
  wizard page share one planner in src/acp/quickstart.rs, write
  acp.default_agent and acp.structured_view only where still default, and print
  each write with how to undo it.

Verified on an isolated data dir: doctor --fix leaves a loadable adapter and a
structured session answers th

**File**: `acp-worker/aoe-agent/src/index.ts` (modified, +1/-24)
```diff
@@ -17,16 +17,12 @@
 import * as acp from "@agentclientprotocol/sdk";
 import { Readable, Writable } from "node:stream";
 import { streamText, tool, stepCountIs, type ModelMessage } from "ai";
-import { anthropic } from "@ai-sdk/anthropic";
-import { openai } from "@ai-sdk/openai";
-import { google } from "@ai-sdk/google";
 import { z } from "zod";
 import { appendTurn, createTranscript, loadTranscript } from "./transcript.ts";
 import { toolCallMeta } from "./aoeMeta.ts";
 import { classifyKind } from "./toolKind.ts";
 import { createAgentStream } from "./transport.ts";
-
-const DEFAULT_MODEL = "claude-opus-4-7";
+import { DEFAULT_MODEL, pickModel } from "./model.ts";
 
 interface SessionState {
   pendingPrompt: AbortController | null;
@@ -262,25 +258,6 @@ function serialiseToolOutput(output: unknown): Record<string, unknown> {
   return { value: output };
 }
 
-/**
- * Map an `AOE_AGENT_MODEL` id onto a provider by bare prefix or an explicit
- * `provider:` prefix. Anything else hits the Anthropic fallback, so
- * local-model ids are not a valid configuration until an openai-compatible
- * branch exists.
- */
-function pickModel(modelId: string) {
-  const providers = [
-    { bare: "claude-", tag: "anthropic:", make: anthropic },
-    { bare: "gpt-", tag: "openai:", make: openai },
-    { bare: "gemini-", tag: "google:", make: google },
-  ];
-  for (const { bare, tag, make } of providers) {
-    if (modelId.startsWith(tag)) return make(modelId.slice(tag.length));
-    if (modelId.startsWith(bare)) return make(modelId);
-  }
-  return anthropic(modelId);
-}
-
 function startSession(sessionId: string, messages: ModelMessage[]): void {
   sessions.set(sessionId, {
     pendingPrompt: null,
```

**File**: `acp-worker/aoe-agent/src/model.ts` (added, +133/-0)
```diff
@@ -0,0 +1,133 @@
+/**
+ * Provider selection for `AOE_AGENT_MODEL`.
+ *
+ * `openai-compatible:<vendor>/<model>` addresses an OpenAI-compatible
+ * gateway: the part after the prefix is the request's `model`, unchanged.
+ * Every other id keeps the mapping it had before extraction (bare
+ * `claude-`/`gpt-`/`gemini-` prefixes, `anthropic:`/`openai:`/`google:`
+ * tags, and Anthropic for anything unrecognised), so no existing id starts
+ * routing somewhere new.
+ */
+
+import { anthropic } from "@ai-sdk/anthropic";
+import { google } from "@ai-sdk/google";
+import { openai } from "@ai-sdk/openai";
+import { createOpenAICompatible } from "@ai-sdk/openai-compatible";
+
+export const DEFAULT_MODEL = "claude-opus-4-7";
+
+/** `AOE_AGENT_MODEL` prefix that selects an OpenAI-compatible gateway. */
+export const GATEWAY_PREFIX = "openai-compatible:";
+
+/** Otari is the gateway AoE ships a default for; `OTARI_BASE_URL` overrides it. */
+export const DEFAULT_GATEWAY_BASE_URL = "https://api.otari.ai/api/v1";
+
+export type ModelRoute = {
+  provider: "anthropic" | "openai" | "google" | "openai-compatible";
+  modelId: string;
+};
+
+type Env = Record<string, string | undefined>;
+
+const PREFIXED_PROVIDERS = [
+  { bare: "claude-", tag: "anthropic:", provider: "anthropic" },
+  { bare: "gpt-", tag: "openai:", provider: "openai" },
+  { bare: "gemini-", tag: "google:", provider: "google" },
+] as const;
+
+export function resolveModelRoute(modelId: string): ModelRoute {
+  if (modelId.startsWith(GATEWAY_PREFIX)) {
+    const gatewayModelId = modelId.slice(GATEWAY_PREFIX.length);
+    if (!gatewayModelId) {
+      throw new Error(
+        `AOE_AGENT_MODEL=${GATEWAY_PREFIX} needs a gateway model id, ` +
+          `for example ${GATEWAY_PREFIX}anthropic/claude-fable-5`,
+      );
+    }
+    return { provider: "openai-compatible", modelId: gatewayModelId };
+  }
+  for (const { bare, tag, provider } of PREFIXED_PROVIDERS) {
+    if (modelId.startsWith(tag)) {
+      return { provider, modelId: modelId.slice(tag.length) };
+    }
+    if (modelId.startsWith(bare)) {
+      return { provider, modelId };
+    }
+  }
+  return { provider: "anthropic", modelId };
+}
+
+/** A gateway endpoint and the key that authenticates it. */
+export type Gateway = {
+  baseUrl: string;
+  apiKey: string | undefined;
+  /** The variable a missing key is reported against. */
+  keyVar: string;
+};
+
+function trimmed(value: string | undefined): string | undefined {
+  return value?.trim() || undefined;
+}
+
+/**
+ * The gateway this host configured, endpoint and key from the same pair. A pair
+ * counts only when its key is set, which is the rule `aoe setup` detects by: an
+ * `OTARI_BASE_URL` beside a complete OpenAI pair belongs to the pair, not to
+ * Otari. With no key at all, the Otari endpoint stays whatever `OTARI_BASE_URL`
+ * says and the missing key is reported.
+ */
+export function gateway(env: Env = process.env): Gateway {
+  const otariBase = trimmed(env.OTARI_BASE_URL)?.replace(/\/+$/, "");
+  const otariKey = trimmed(env.OTARI_API_KEY);
+  if (otariKey) {
+    return {
+      baseUrl: otariBase ?? DEFAULT_GATEWAY_BASE_URL,
+      apiKey: otariKey,
+      keyVar: "OTARI_API_KEY",
+    };
+  }
+  const openaiBase = trimmed(env.OPENAI_BASE_URL)?.replace(/\/+$/, "");
+  const openaiKey = trimmed(env.OPENAI_API_KEY);
+  if (openaiBase && openaiKey) {
+    return {
+      baseUrl: openaiBase,
+      apiKey: openaiKey,
+      keyVar: "OPENAI_API_KEY",
+    };
+  }
+  return {
+    baseUrl: otariBase ?? DEFAULT_GATEWAY_BASE_URL,
+    apiKey: undefined,
+    keyVar: "OTARI_API_KEY",
+  };
+}
+
+/** Gateway endpoint alone, for messages. */
+export function gatewayBaseUrl(env: Env = process.env): string {
+  return gateway(env).baseUrl;
+}
+
+export function pickModel(modelId: string, env: Env = process.env) {
+  const route = resolveModelRoute(modelId);
+  switch (route.provider) {
+    case "anthropic":
+      return anthropic(route.modelId);
+    case "openai":
+      return openai(route.modelId);
+    case "google":
+      return google(route.modelId);
+    case "openai-compatible": {
+      const { baseUrl, apiKey, keyVar } = gateway(env);
+      if (!apiKey) {
+        process.stderr.write(
+          `[aoe-agent] ${keyVar} is not set; requests to ${baseUrl} will be unauthenticated\n`,
+        );
+      }
+      return createOpenAICompatible({
+        name: "openai-compatible",
+        baseURL: baseUrl,
+        apiKey,
+      })(route.modelId);
+    }
+  }
+}
```

**File**: `acp-worker/aoe-agent/test/model.test.ts` (added, +123/-0)
```diff
@@ -0,0 +1,123 @@
+import { test } from "node:test";
+import assert from "node:assert/strict";
+import {
+  DEFAULT_GATEWAY_BASE_URL,
+  GATEWAY_PREFIX,
+  gateway,
+  gatewayBaseUrl,
+  resolveModelRoute,
+} from "../src/model.ts";
+
+test("existing model ids keep routing to their original provider", () => {
+  const cases: [string, string, string][] = [
+    // Bare prefixes, untouched.
+    ["claude-opus-4-7", "anthropic", "claude-opus-4-7"],
+    ["gpt-5", "openai", "gpt-5"],
+    ["gemini-2.5-pro", "google", "gemini-2.5-pro"],
+    // Explicit tags, whose prefix is stripped.
+    ["anthropic:claude-sonnet-4-5", "anthropic", "claude-sonnet-4-5"],
+    ["openai:gpt-5-mini", "openai", "gpt-5-mini"],
+    ["google:gemini-2.5-flash", "google", "gemini-2.5-flash"],
+    // Unrecognised ids still fall back to Anthropic.
+    ["some-local-model", "anthropic", "some-local-model"],
+    ["vendor/model-without-prefix", "anthropic", "vendor/model-without-prefix"],
+  ];
+  for (const [modelId, provider, resolved] of cases) {
+    assert.deepEqual(resolveModelRoute(modelId), { provider, modelId: resolved }, modelId);
+  }
+});
+
+test("a gateway id keeps its vendor-namespaced model id intact", () => {
+  assert.deepEqual(resolveModelRoute(`${GATEWAY_PREFIX}anthropic/claude-fable-5`), {
+    provider: "openai-compatible",
+    modelId: "anthropic/claude-fable-5",
+  });
+  assert.deepEqual(resolveModelRoute(`${GATEWAY_PREFIX}moonshotai/kimi-k3.1-pro`), {
+    provider: "openai-compatible",
+    modelId: "moonshotai/kimi-k3.1-pro",
+  });
+  // GPT-shaped gateway ids stay gateway ids: the prefix decides the provider.
+  assert.deepEqual(resolveModelRoute(`${GATEWAY_PREFIX}gpt-5`), {
+    provider: "openai-compatible",
+    modelId: "gpt-5",
+  });
+});
+
+test("a gateway id without a model is refused", () => {
+  assert.throws(() => resolveModelRoute(GATEWAY_PREFIX), /needs a gateway model id/);
+});
+
+test("the gateway base URL defaults to Otari and honours the override", () => {
+  assert.equal(gatewayBaseUrl({}), DEFAULT_GATEWAY_BASE_URL);
+  // The /api prefix is required: Otari serves /api/v1, not /v1.
+  assert.equal(DEFAULT_GATEWAY_BASE_URL, "https://api.otari.ai/api/v1");
+
+  assert.equal(
+    gatewayBaseUrl({ OTARI_BASE_URL: "http://gateway.internal:4000/v1" }),
+    "http://gateway.internal:4000/v1",
+  );
+  // Trailing slashes would double up when the provider appends /chat/completions.
+  assert.equal(
+    gatewayBaseUrl({ OTARI_BASE_URL: "http://gateway.internal:4000/v1//" }),
+    "http://gateway.internal:4000/v1",
+  );
+  // A blank override is not a base URL.
+  assert.equal(gatewayBaseUrl({ OTARI_BASE_URL: "  " }), DEFAULT_GATEWAY_BASE_URL);
+});
+
+test("the gateway takes its endpoint and key from the same pair", () => {
+  const otari = {
+    OTARI_BASE_URL: "http://otari.internal/v1",
+    OTARI_API_KEY: "otari-key",
+    OPENAI_BASE_URL: "http://openai.internal/v1",
+    OPENAI_API_KEY: "openai-key",
+  };
+  // The Otari pair wins when this host configured it.
+  assert.deepEqual(gateway(otari), {
+    baseUrl: "http://otari.internal/v1",
+    apiKey: "otari-key",
+    keyVar: "OTARI_API_KEY",
+  });
+
+  // Setup recognises an existing OpenAI-compatible gateway; the adapter has to
+  // call that endpoint with that key rather than falling back to Otari.
+  const detected = { OPENAI_BASE_URL: "http://gateway.internal:4000/v1/", OPENAI_API_KEY: "key" };
+  assert.deepEqual(gateway(detected), {
+    baseUrl: "http://gateway.internal:4000/v1",
+    apiKey: "key",
+    keyVar: "OPENAI_API_KEY",
+  });
+
+  // No pair at all: Otari's root, with the key reported against Otari.
+  assert.deepEqual(gateway({}), {
+    baseUrl: DEFAULT_GATEWAY_BASE_URL,
+    apiKey: undefined,
+    keyVar: "OTARI_API_KEY",
+  });
+  // A key with no endpoint still addresses Otari.
+  assert.deepEqual(gateway({ OTARI_API_KEY: "k" }), {
+    baseUrl: DEFAULT_GATEWAY_BASE_URL,
+    apiKey: "k",
+    keyVar: "OTARI_API_KEY",
+  });
+  // A lone `OTARI_BASE_URL` beside a complete OpenAI pair is not the Otari pair:
+  // `aoe setup` detects that OpenAI gateway, so the adapter has to call its
+  // endpoint with its key instead of Otari's URL without one.
+  const mixed = {
+    OTARI_BASE_URL: "http://otari.internal/v1",
+    OPENAI_BASE_URL: "http://gateway.internal:4000/v1",
+    OPENAI_API_KEY: "key",
+  };
+  assert.deepEqual(gateway(mixed), {
+    baseUrl: "http://gateway.internal:4000/v1",
+    apiKey: "key",
+    keyVar: "OPENAI_API_KEY",
+  });
+  // An endpoint with no key is no pair in either place, so the Otari root
+  // answers and the key is reported against Otari.
+  assert.deepEqual(gateway({ OPENAI_BASE_URL: "http://gw/v1" }), {
+    baseUrl: DEFAULT_GATEWAY_BASE_URL,
+    apiKey: undefined,
+    keyVar: "OTARI_API_KEY",
+  });
+});
```

**File**: `docs/adr/0004-cli-writes-through-the-daemon.md` (modified, +1/-1)
```diff
@@ -11,7 +11,7 @@ Today almost every mutating CLI command writes `sessions.json`, tmux, worktrees
 - **Opt-out:** a global `--no-autostart` flag, also read from `AOE_NO_AUTOSTART=1`, honored by the CLI and the TUI. With it, a missing Daemon is a hard fail.
 - **Auto-start is announced** with one line on stderr (`Started aoe daemon (pid N)`), also under `--json`, so stdout stays parseable.
 - **Session state goes only through the Daemon:** `add`, `remove`, `send`, every `session` subcommand, `group`, `worktree cleanup`, and `acp stop|kill|restart`. Commands without an endpoint get one; `session empty-trash` gets a bulk purge endpoint rather than a Client-side loop, which would reopen #2541. A migrated command has no local path.
-- **Config the Daemon reads goes only through the Daemon:** `profile`, `project`, `skill`, `plugin` (its local fallback in `plugin enable|disable` is removed), `telemetry` and `cityhall apply`. The Daemon is the single writer of what it consumes, so no config watcher is needed and remote Clients work.
+- **Config the Daemon reads goes only through the Daemon:** `profile`, `project`, `skill`, `plugin` (its local fallback in `plugin enable|disable` is removed), `telemetry`, `cityhall apply` and the `setup` write (`POST /api/acp/quickstart`), which a remote Daemon would otherwise not see. The Daemon is the single writer of what it consumes, so no config watcher is needed and remote Clients work.
 - **Stays local, never auto-starts:**
   - Client assets: `theme export`.
   - Files on the Daemon host: `init`, `hooks approve`. They only make sense when the Client runs on that host.
```

**File**: `docs/cli/reference.md` (modified, +16/-0)
```diff
@@ -8,6 +8,7 @@ This document contains the help content for the `aoe` command-line program.
 * [`aoe add`↴](#aoe-add)
 * [`aoe agents`↴](#aoe-agents)
 * [`aoe init`↴](#aoe-init)
+* [`aoe setup`↴](#aoe-setup)
 * [`aoe list`↴](#aoe-list)
 * [`aoe ps`↴](#aoe-ps)
 * [`aoe logs`↴](#aoe-logs)
@@ -159,6 +160,7 @@ Run without arguments to launch the TUI dashboard.
 * `add` — Add a new session
 * `agents` — List supported agents and their install status
 * `init` — Initialize .agent-of-empires/config.toml in a repository
+* `setup` — Configure the default Structured view in one run: the bundled aoe-agent adapter, structured view as the new-session default, and the Otari steps when no provider key is present. Never overwrites a value you set
 * `list` — List all sessions
 * `ps` — Show a substrate-agnostic runtime view of in-flight sessions (tmux agent panes and ACP structured-view workers), one row each
 * `logs` — View the configured AoE log file with a pretty viewer
@@ -277,6 +279,20 @@ Initialize .agent-of-empires/config.toml in a repository
 
 
 
+## `aoe setup`
+
+Configure the default Structured view in one run: the bundled aoe-agent adapter, structured view as the new-session default, and the Otari steps when no provider key is present. Never overwrites a value you set
+
+**Usage:** `aoe setup [OPTIONS]`
+
+###### **Options:**
+
+* `--quick` — Never prompt. The bundled adapter is installed only with `--install-adapter` or an `acp.allow_agent_install` already set; otherwise the command that installs it is printed
+* `--install-adapter` — Consent to installing the bundled `aoe-agent` adapter into the data dir (no global npm install, no sudo)
+* `--agent <AGENT>` — Default to this agent, which must already be on the machine, instead of the bundled one. Reuses the CLI you already have and its login. A rerun without this flag keeps the default it finds; passing it changes that default
+
+
+
 ## `aoe list`
 
 List all sessions
```

**File**: `docs/structured-view.md` (modified, +10/-2)
```diff
@@ -6,6 +6,7 @@ AoE is the client of the [Agent Client Protocol](https://agentclientprotocol.com
 
 ![The structured view rendering an agent's plan, tool-call cards, and a pending approval](assets/structured-view/overview.png)
 
+- **[Quickstart](structured-view/quickstart.md)**: the default path, the bundled `aoe-agent` on Otari, and model ids.
 - **[Interface](structured-view/interface.md)**: surfaces, keybinds, composer, queued prompts, timeline grouping.
 - **[Modes, approvals & model controls](structured-view/controls.md)**: permission modes, approval cards, notifications, model selectors.
 - **[Troubleshooting](structured-view/troubleshooting.md)**: the security model and a field guide to each failure mode.
@@ -26,7 +27,7 @@ aoe ships an ACP registry entry for each tool whose ACP server we've verified. F
 | `omp` | `omp acp` (native) | `curl -fsSL https://omp.sh/install \| sh` | provider environment or OMP login |
 | `kimi` | `kimi acp` (native) | `curl -fsSL https://code.kimi.com/kimi-code/install.sh \| bash` | `kimi login`, or provider env |
 | `prime-agent` | `prime-agent --mode acp` (native 0.10.x) | `curl -fsSL https://app.primeintellect.ai/prime-agent/install.sh \| sh` | `/login` once, or provider env |
-| `aoe-agent` | bundled (Vercel AI SDK 7, runs on the resolved Node) | `aoe acp doctor --fix --adapter aoe-agent` installs it into the data dir; nothing to install globally | provider env vars |
+| `aoe-agent` (default) | bundled (Vercel AI SDK 7, runs on the resolved Node) | `aoe setup`, or `aoe acp doctor --fix --adapter aoe-agent`, installs it into the data dir; nothing to install globally | provider env vars, or Otari via `OTARI_API_KEY` |
 
 
 Gemini CLI is deprecated upstream for individual accounts since 2026-06-18. Enterprise and API-key authentication remain valid; Antigravity CLI is the replacement for consumer accounts.
@@ -45,7 +46,7 @@ Each built-in adapter receives only verified provider variables from the Daemon'
 | `codex` | `CODEX_API_KEY`, `OPENAI_API_KEY`, `OPENAI_BASE_URL`, `CODEX_HOME` |
 | `opencode` | `ANTHROPIC_API_KEY`, `OPENAI_API_KEY`, `GOOGLE_GENERATIVE_AI_API_KEY`, `GOOGLE_API_KEY`, `GEMINI_API_KEY`, `OPENROUTER_API_KEY`, `OPENCODE_API_KEY` |
 | `gemini` | `GEMINI_API_KEY`, `GOOGLE_API_KEY`, `GOOGLE_GENAI_USE_VERTEXAI`, `GOOGLE_APPLICATION_CREDENTIALS`, `GOOGLE_CLOUD_PROJECT`, `GOOGLE_CLOUD_LOCATION` |
-| `aoe-agent` | `ANTHROPIC_API_KEY`, `OPENAI_API_KEY`, `OPENAI_BASE_URL`, `GOOGLE_GENERATIVE_AI_API_KEY` |
+| `aoe-agent` | `ANTHROPIC_API_KEY`, `OPENAI_API_KEY`, `OPENAI_BASE_URL`, `GOOGLE_GENERATIVE_AI_API_KEY`, `OTARI_API_KEY`, `OTARI_BASE_URL` |
 | `prime-agent` | `PRIME_API_KEY`, `PRIME_TEAM_ID`, and its verified provider, Vertex, Bedrock and AWS credential-chain keys. See the [adapter allowlists](https://github.com/agent-of-empires/agent-of-empires/blob/main/src/acp/install_hints.rs). |
 
 `vibe`, `pi`, `omp`, `kimi` and custom adapters have no ambient provider allowlist. Supply host auth through `extra_env`, `environment`, or opt-in `session.inherit_host_environment`. Sandbox auth uses `sandbox.environment`; whole-host inheritance never crosses that boundary. Verified provider keys can cross, but ambient file/directory selectors, including config roots and AWS credential files, cannot: managed config roots are already mounted at canonical container paths. Explicit `provider_env` values are separate from ambient filtering. Drops are logged under `acp` with the key and reason.
@@ -112,6 +113,13 @@ Capabilities depend on channels the adapter advertises; unavailable mode, slash-
 
 ## Quickstart
 
+One command configures the default: `aoe setup` installs the bundled `aoe-agent` adapter
+with consent, sets `acp.default_agent = "aoe-agent"` and `acp.structured_view = "structured"`
+without overwriting values you set, and prints the Otari account steps when no provider key is
+present. See [Structured View Quickstart](structured-view/quickstart.md) for the flag list,
+the model id forms (`claude-`, `gpt-`, `gemini-`, `anthropic:`, `openai:`, `google:`, and
+`openai-compatible:<vendor>/<model>` for a gateway) and undo instructions.
+
 In the web dashboard, create a session and choose an ACP-capable agent; **Structured** defaults on. In the TUI dialog the default is terminal view; tick Structured there. Set `acp.structured_view` to `terminal` to preselect terminal view, or `off` to hide the option. The CLI defaults to terminal view; opt in with:
 
 ```bash
```

**File**: `docs/structured-view/quickstart.md` (added, +130/-0)
```diff
@@ -0,0 +1,130 @@
+# Structured View Quickstart
+
+The default AoE session is a **Structured view** session running the bundled `aoe-agent`
+adapter against **Otari**, Mozilla AI's model gateway. Nothing global gets installed, no
+`[acp]` section has to be hand-written, and the only thing you supply is the Otari key.
+
+```bash
+aoe setup
+```
+
+`aoe setup` prints every setting it wrote, how to undo it, and the session command that fits
+this machine; it starts nothing itself. Where it installed the bundled adapter, that command
+is:
+
+```bash
+aoe add . --agent aoe-agent --structured-view \
+  --model openai-compatible:anthropic/claude-fable-5
+```
+
+Two things have to be in place first. The model id is what routes the turn through Otari, so
+a session needs `OTARI_API_KEY` ([Create an Otari account](#create-an-otari-account)
+below); a direct-provider model such as `claude-opus-4-7` uses that provider's key instead,
+and [Choosing the model](#choosing-the-model) has the other forms. And the bundled adapter
+has to be installed: if no install was agreed to, `aoe setup` falls back to an agent that is
+already on the machine and names it in the command it prints. On a machine with no such
+agent, it keeps `aoe-agent` and prints the install command, so install the adapter before
+running this. With `[acp] restrict_agents` on, only agents in `acp.allowed_agents` are
+chosen; if none of them is available, setup stops and names the list instead of saving a
+default the supervisor would refuse.
+
+## What `aoe setup` does
+
+| Step | Effect |
+|------|--------|
+| Detect | Reads what `aoe agents` and `aoe acp doctor` already report: which agents resolve on this machine, and whether the bundled adapter is installed. |
+| Default the agent | Writes `acp.default_agent = "aoe-agent"`, the one adapter AoE ships and maintains, while nothing is saved there. A saved value is kept, and `--agent` is how you change it. An agent `acp.allowed_agents` does not permit is never suggested, saved, or installed. |
+| Default the view | Writes `acp.structured_view = "structured"` while it is still `auto`. `terminal` and `off` are left alone. |
+| Pick the model | Unless a detected `OPENAI_BASE_URL` gateway supplies its own model ids, writes `acp.acp_defaults.aoe-agent.model = "openai-compatible:anthropic/claude-fable-5"` while that agent has no model. Without it the adapter's own default is an Anthropic id your Otari key cannot authenticate. The model is written before a key exists, so exporting `OTARI_API_KEY` afterwards is enough. A model you set for `aoe-agent` is kept. |
+| Install the adapter | Offers the bundled `aoe-agent` adapter with consent. It installs into the data dir with bundled Node's npm, exactly as `aoe acp doctor --fix --adapter aoe-agent` does. |
+| Otari guidance | With no gateway credential present, prints the account steps below. Setup never blocks on it. |
+
+Every step except the write looks at this machine, while the write reaches the host its Daemon
+runs on. With `AOE_DAEMON_URL` set to another host those are two different machines, so
+`aoe setup` stops before doing anything and asks to be run there instead.
+
+Flags:
+
+- `--quick` never prompts. The adapter is installed only with `--install-adapter` or an
+  `acp.allow_agent_install = true` already in `config.toml`; otherwise the install command is
+  printed.
+- `--install-adapter` is the consent, so an unattended run can install in one go.
+- `--agent <name>` defaults to an agent that is already on this machine instead of the
+  bundled one. Reusing `claude`, `codex`, `opencode` and friends keeps their existing login
+  and needs no provider key of its own.
+
+Re-running is safe: a setting already at the target value is not written again, and a run
+without `--agent` never overwrites a default you saved (including one written by an earlier
+`--agent` run). To undo, edit `config.toml` (see
+`aoe settings explain acp.default_agent`) and remove the key, which restores the built-in
+`claude-code`, or set it to the agent you want.
+
+## Create an Otari account
+
+`aoe-agent` needs a provider key; Otari is the gateway AoE defaults to.
+
+1. Create a free account with GitHub, Google or email: https://otari.ai/dashboard/#/signup
+2. Create an API key in the dashboard.
+3. Export it where `aoe serve` runs. The Otari model `aoe setup` saved is already in place,
+   so nothing else needs configuring:
+   ```bash
+   export OTARI_API_KEY="paste-the-key-here"
+   ```
+4. Start a session, pinning an id from Otari's catalogue if you want one other than the saved
+   model:
+   ```bash
+   aoe add . --agent aoe-agent --structured-view \
+     --model openai-compatible:anthropic/claude-fable-5
+   ```
+
+Otari serves an OpenAI-compatible API at `https://api.otari.ai/api/v1` (the `/api` prefix is
+part of the path). Its model ids are vendor-namespaced, so a gateway id always carries the
+`openai-compatible:` prefix described below.
+
+- Getting started: https://doc
```

**File**: `src/acp/adapters.rs` (modified, +106/-0)
```diff
@@ -50,6 +50,14 @@ pub const BUNDLED_ADAPTERS: &[BundledAdapter] = &[
                 "src/index.ts",
                 include_bytes!("../../acp-worker/aoe-agent/src/index.ts"),
             ),
+            (
+                "src/aoeMeta.ts",
+                include_bytes!("../../acp-worker/aoe-agent/src/aoeMeta.ts"),
+            ),
+            (
+                "src/model.ts",
+                include_bytes!("../../acp-worker/aoe-agent/src/model.ts"),
+            ),
             (
                 "src/toolKind.ts",
                 include_bytes!("../../acp-worker/aoe-agent/src/toolKind.ts"),
@@ -165,6 +173,23 @@ fn sha256_hex(bytes: &[u8]) -> String {
     out
 }
 
+/// Whether `binary` can start a turn here: installed and current, and its Node
+/// runtime can run in-tree sources. The readiness rule `aoe setup` and the
+/// wizard report is this one, so neither can call an adapter ready that launch
+/// would refuse.
+pub fn runtime_is_ready(app_dir: &Path, binary: &str) -> bool {
+    if !installation_is_current(app_dir, binary) {
+        return false;
+    }
+    if !ships_sources(binary) {
+        return true;
+    }
+    match crate::acp::node::resolve_for("", app_dir, true) {
+        Ok(node) => crate::acp::node::supports_strip_types(&node.version),
+        Err(_) => false,
+    }
+}
+
 /// The Node an in-tree adapter would launch with, when it cannot run the
 /// adapter's sources: the version string, for the refusal message.
 pub fn runtime_too_old_for(app_dir: &Path, binary: &str) -> Option<String> {
@@ -556,6 +581,87 @@ mod tests {
         assert!(installed.exists(), "the real install must never be swept");
     }
 
+    /// Every relative import reachable from an in-tree adapter's entry must be
+    /// in its `sources`, or the installed copy dies at import time while its
+    /// digest still reports itself current (#5834).
+    #[test]
+    fn bundled_sources_cover_every_relative_import() {
+        let root = Path::new(env!("CARGO_MANIFEST_DIR")).join("acp-worker");
+        for adapter in BUNDLED_ADAPTERS.iter().filter(|a| a.entry.is_some()) {
+            let entry = adapter.entry.unwrap();
+            let listed: Vec<&str> = adapter.sources.iter().map(|(path, _)| *path).collect();
+            let dir = root.join(adapter.binary);
+            let mut pending = vec![entry.to_string()];
+            let mut visited: Vec<String> = Vec::new();
+            while let Some(source) = pending.pop() {
+                if visited.contains(&source) {
+                    continue;
+                }
+                assert!(
+                    listed.contains(&source.as_str()),
+                    "{} reaches {source} but does not list it in `sources`",
+                    adapter.binary
+                );
+                let path = dir.join(&source);
+                let text = std::fs::read_to_string(&path)
+                    .unwrap_or_else(|e| panic!("{}: read {}: {e}", adapter.binary, path.display()));
+                pending.extend(relative_imports(&text, &source));
+                visited.push(source);
+            }
+        }
+    }
+
+    /// Relative import specifiers in `source`, resolved against the importing
+    /// file's path so a nested module maps onto the same key `sources` uses.
+    fn relative_imports(source: &str, importer: &str) -> Vec<String> {
+        let base = Path::new(importer).parent().unwrap_or(Path::new(""));
+        let mut found = Vec::new();
+        for needle in ["from \"", "import \""] {
+            let mut rest = source;
+            while let Some(start) = rest.find(needle) {
+                rest = &rest[start + needle.len()..];
+                let Some(end) = rest.find('"') else { break };
+                let specifier = &rest[..end];
+                rest = &rest[end..];
+                if !specifier.starts_with("./") && !specifier.starts_with("../") {
+                    continue;
+                }
+                found.push(normalise(&base.join(specifier)));
+            }
+        }
+        found
+    }
+
+    fn normalise(path: &Path) -> String {
+        let mut parts: Vec<std::ffi::OsString> = Vec::new();
+        for component in path.components() {
+            match component {
+                std::path::Component::CurDir => {}
+                std::path::Component::ParentDir => {
+                    parts.pop();
+                }
+                other => parts.push(other.as_os_str().to_os_string()),
+            }
+        }
+        parts
+            .iter()
+            .map(|p| p.to_string_lossy())
+            .collect::<Vec<_>>()
+            .join("/")
+    }
+
+    #[test]
+    fn bundled_sources_are_all_embedded() {
+        for adapter in BUNDLED_ADAPTERS.iter().filter(|a| a.entry.is_some()) {
+            let entry = adapter.entry.unwrap();
+            assert!(
+                adapter.sources.iter().any(|(path, _)| *path == entry),
+                "{}: entry {entry} is not among its own sources
```

#### Recent Merged Pull Requests:
- **PR #6601** (2026-12-05): test(tui): require a fresh snapshot after reconnect (@jerome-benoit)
- **PR #6588** (2026-12-05): test(web): mock the plan file load in the plan modal link spec (@njbrake)
- **PR #6582** (2026-12-05): chore: remove obsolete Castellan config (@jerome-benoit)
- **PR #6580** (2026-12-05): fix(ci): separate approval waits from run failures (@jerome-benoit)
- **PR #6572** (2026-12-04): fix(web): keep Compose in the typing bar while the key row is hidden (@njbrake)
- **PR #6571** (2026-12-04): fix: notify maintainers of pending queue handoffs (@jerome-benoit)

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

## X. session): stop a sandboxed Claude resuming a conversation id its container never

**RULE**:
When implementing operations in `docs/guides/session-resume.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in agent-of-empires/agent-of-empires. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `d6ce4ade`: session): stop a sandboxed Claude resuming a conversation id its container never wrote. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `docs/guides/session-resume.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
When a launch requests resume, AoE preserves an unknown stored ID and attempts it only when native execution resolves. A qualified capture can establish its binding. If the native resume probe fails, AoE preserves the ID, records a durable failure marker, and returns `resume_failed` without starting fresh in that call. The probe watches a host resume for about 2 seconds. A sandboxed resume of an agent whose detection can read idle from the screen, by a manifest rule other than its hook or title, is watched for up to 10 seconds, until the screen reads idle, because the agent starts inside the container after `docker exec` does. Other sandboxed agents get the host's probe.
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
When a launch requests resume, AoE preserves an unknown stored ID and attempts it only when native execution resolves. A qualified capture can establish its binding. If the native resume probe fails, AoE preserves the ID, records a durable failure marker, and returns `resume_failed` without starting fresh in that call.
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `d6ce4ade` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

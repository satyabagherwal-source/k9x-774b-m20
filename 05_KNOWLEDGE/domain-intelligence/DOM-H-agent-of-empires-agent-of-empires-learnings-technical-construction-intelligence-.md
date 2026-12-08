# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: agent-of-empires-agent-of-empires-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "agent-of-empires-agent-of-empires-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-08T22:43:35.060Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-agent-of-empires-agent-of-empires-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [agent-of-empires-agent-of-empires-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-08T22:43:35.060Z`  
> **Learning ID**: `LEARN-EVO-agent-of-empires-agent-of-empires-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: I (Content & Information Intelligence), G (Architecture Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), D (Research & Knowledge Intelligence), L (Deployment & Operations Intelligence), J (Search & Distribution Intelligence), B (Product Intelligence), F (Design Intelligence)
- **Confidence Rating**: 56%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from agent-of-empires-agent-of-empires-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/agent-of-empires-agent-of-empires-learnings.md`  
> **Source**: github ([https://github.com/agent-of-empires/agent-of-empires](https://github.com/agent-of-empires/agent-of-empires))  
> **Source Version**: `a6b32ffb`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-08T22:43:18.552Z  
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
> **Harvest Timestamp**: 2026-12-08T22:43:18.546Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `agent-of-empires/agent-of-empires`
- **Description**: Manage multiple Claude Code, OpenCode agents from either TUI or Web for easy access on mobile. Also supports Mistral Vibe, Codex CLI, Gemini CLI, Pi.dev, Copilot CLI, Factory Droid Coding.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 5418 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: Cargo.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `acp-worker/aoe-agent/src/aoeMeta.ts`
```
/**
 * `_meta.aoe` v3 for outgoing updates, see
 * docs/development/internals/acp-primitive-contract.md. Its own module so it
 * is testable without connecting to stdio.
 */

/** The idempotency key makes a re-sent tool call a no-op in core. */
export function toolCallMeta(toolCallId: string, label: string) {
  return {
    aoe: {
      v: 3,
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
import { shellInvocation } from "./shell.ts";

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
        "Run a shell command and capture its output. Used for one-shot tasks; long-running processes are not supported. Do not background work with `&`, which holds the output and stalls the call until the process exits.",
      inputSchema: z.object({
        command: z
          .string()
          .describe(
            "Shell line to run under `/bin/sh -c`, so pipes, `&&` and globs work. When `args` is present, this is instead the path of the program to run.",
          ),
        args: z
          .array(z.string())
          .optional()
          .describe(
            "Arguments for the program in `command`, each passed as one word. Any `args`, even an empty array, runs `command` as a program path; omit `args` to run `command` as a shell line.",
          ),
      }),
      execute: async ({ command, args }) => {
        const { terminalId } = await client.request("terminal/create", {
          sessionId,
          ...shellInvocation(command, args),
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

### Core Architecture Module: `acp-worker/aoe-agent/src/shell.ts`
```
/**
 * ACP `terminal/create` takes a program plus argv and runs it without a shell,
 * so a model-written script such as `pwd && ls -la` needs an explicit shell.
 *
 * Its own module so it is testable: `index.ts` calls `main()` at module scope.
 */

const SHELL = "/bin/sh";

/** The `terminal/create` payload: a program and the argv it runs with. */
export interface ShellInvocation {
  command: string;
  args: string[];
}

/**
 * With no `args`, `command` is a shell line: it runs verbatim under `sh -c`,
 * so the shell syntax the model wrote survives.
 *
 * With `args`, even an empty array, `command` is the program: program and argv
 * go to ACP unchanged, so a path with spaces or quotes stays one executable and
 * no shell can reinterpret it as a builtin or alias.
 */
export function shellInvocation(
  command: string,
  args?: readonly string[],
): ShellInvocation {
  if (args === undefined) {
    return { command: SHELL, args: ["-c", command] };
  }
  return { command, args: [...args] };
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
use crate::acp::acp_client::pre_assignment::CarriedPrompts;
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
    /// Accepted before `cmd_rx`; stays shared until popped so a stop or a
    /// second restart still sees what has not run.
    pub(super) carried_prompts: CarriedPrompts,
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
            // Carried and fallback prompts go first. They wait while an adopted turn is
            // outstanding, since sending now would supersede it; new prompts queue behind them.
            let queued = if shared.adopted_turn_active.load(Ordering::Relaxed) {
                None
            } else {
                self.carried_prompts
                    .pop_front()
                    .or_else(|| self.pending_prompts.pop_front())
            };
            let cmd = match queued {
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


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #6702** (2026-12-08): **Forward scrollbar: queued notches and a thumb drag keep scrolling a terminal after it goes inactive**
  *Symptoms*: Drafted with Claude Opus 5.5 via a conversation with klubrake.  Found in review of #6670 (CodeRabbit thread 4832690284, and jerome-benoit's approval review). Part of #6561.  ## What happens The forward scrollbar beside a full-screen mouse app keeps scrolling a terminal after it goes inactive (deselected, or its selection held): - **Queued notches.** A held arrow or a Page button queues wheel notches in `NotchPacer` (`web/src/components/live-terminal/pacing.ts`). With #6670 a hold ends when the scrollbar is disabled, but the pacer keeps its backlog, and its fallback timer still sends it through `forwardWheel`: up to 64 notches reach the pane after it was deselected. - **Thumb drag.** A drag in progress keeps its `requestAnimationFrame` loop calling `scrollNotches` while `disabled` is true, until the pointer is released.  ## Expected When the scrollbar becomes disabled, a drag in progress ends and the pacer drops any queued notches, so nothing more reaches the inactive pane.  ## Where - `web/src/components/live-terminal/ForwardScrollbar.tsx`: the unmount-only `stopDrag` effect; `disabled` isn't watched for a drag or the queue. - `MobileLiveTerminal.tsx` passes the pacer's cancel as `cancelScroll`.  ## Done when - Disabling the scrollbar during a hold drops the queued notches (`cancelScroll` runs), and enabling again doesn't resume. - Disabling it during a drag ends the drag: the thumb springs back and no further notches go out. - Rows in `ForwardScrollbar.test.tsx` for both, ea

- **Issue #6668** (2026-12-07): **TUI: a dismissed sandbox image update can come back after a newer one is dismissed**
  *Symptoms*: Drafted with Claude Opus 5.5 via a conversation with klubrake.   Follow-up from Seluj78's review of #5942.  The TUI remembers one dismissed image digest (`dismissed_image_digest` in `src/tui/app.rs`), and the Daemon saves one (`app_state.dismissed_image_digest`, reported as `dismissed_digest` by `image-status`). Dismissing D1 and then D2 replaces D1 in both places, so if the image tag moves back to D1, its update is offered again. On a Daemon that cannot save the dismissal, the TUI's slot is the only record, so this happens within one run as well.  It needs the tag to go back to a digest that was already offered, so it should be rare. A fix could keep the digests dismissed during this run as a small set in the TUI, so none of them is offered again on that run, whether or not the Daemon saved them. Keeping a set across restarts would change the saved schema (`app_state.dismissed_image_digest` is one string) and need a migration in `src/migrations/`, so it is worth deciding first whether a dismissed digest should stay dismissed after a newer one.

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

### Incident Patch 1: `bb8ed75b` (2026-12-08)
**Commit Message**: fix(acp): carry prompts accepted before assignment across restart (#6195)

* fix(acp): track prompts accepted before the session is assigned (#5270)

A client now records each prompt until its session is assigned, so a restart
can take them synchronously. The old command loop skips a handed-off prompt,
and a replacement's connection runs carried prompts first, after session/new.

Co-Authored-By: Claude Sonnet 5.5 <[REDACTED_EMAIL]>

* fix(acp): let a restart handoff stop owe a non-publishing Stopped (#5270)

A real stop replaces an unpublished handoff debt; a handoff after a real
reason keeps the real reason.

Co-Authored-By: Claude Sonnet 5.5 <[REDACTED_EMAIL]>

* fix(acp): carry pre-assignment prompts across a restart (#5270)

Restart takes the old worker's unassigned prompts after the submission
barrier, stops it with the handoff policy, and hands them to the replacement.
A failed replacement ends the turn Stopped(user_stopped) once; force stop
drops carried prompts.

Co-Authored-By: Claude Sonnet 5.5 <[REDACTED_EMAIL]>

* fix(web): drop the Restart caption now that a pending prompt survives it (#5270)

The server now carries a prompt accepted before session assignment across
Re

**File**: `docs/structured-view/troubleshooting.md` (modified, +1/-1)
```diff
@@ -75,7 +75,7 @@ Some adapters finish a turn, stream the final message and end-of-turn usage, but
 
 - Read `aoe acp logs --session <id>`, or **Open agent log** on the red startup-error banner.
 - Check the connection chrome at the top of the view for reconnect status.
-- A new session whose agent hasn't started after 30 seconds offers **Restart** on its startup line, which replaces the start in progress. A message you sent while it was starting is stopped; send it again once the agent is ready.
+- A new session whose agent hasn't started after 30 seconds offers **Restart** on its startup line, which replaces the start in progress. A message you sent while it was starting is delivered once after Restart. If the replacement fails to start, that message is stopped; send it again once the agent is ready.
 - A repeatedly-failing worker is parked with a red "session parked" banner: retry from the dashboard or run `aoe acp restart <session>`.
 
 The view auto-reconnects with exponential backoff if the WebSocket drops and resumes the transcript where it left off. A **Reconnecting…** line shows only once a drop outlasts two seconds, and not while the dashboard's Daemon unreachable banner already says so; once the attempts are exhausted it offers **Reconnect**, and returning the tab to the foreground reconnects immediately.
```

**File**: `src/acp/acp_client/commands.rs` (modified, +4/-1)
```diff
@@ -16,11 +16,13 @@ use crate::acp::state::TurnIdentity;
 /// receives, and refs to the stored attachments among them, which a refusal
 /// hands back so Retry resends the same payload.
 #[derive(Debug, Clone, Default)]
-pub(super) struct PromptInput {
+pub(crate) struct PromptInput {
     pub(super) blocks: Vec<ContentBlock>,
     pub(super) attachments: Vec<PromptAttachmentRef>,
     /// What the user typed when `blocks` carry more (default instructions).
     pub(super) original: Option<String>,
+    /// Names this prompt in the client's pre-assignment tracker; 0 when untracked.
+    pub(super) token: u64,
 }
 
 impl PromptInput {
@@ -39,6 +41,7 @@ impl From<Vec<ContentBlock>> for PromptInput {
             blocks,
             attachments: Vec::new(),
             original: None,
+            token: 0,
         }
     }
 }
```

**File**: `src/acp/acp_client/connection/command_loop.rs` (modified, +35/-2)
```diff
@@ -31,6 +31,7 @@ use crate::acp::acp_client::delete::handle_delete_session_cmd;
 use crate::acp::acp_client::errors::acp_internal_error;
 use crate::acp::acp_client::errors::AcpError;
 use crate::acp::acp_client::lifecycle::LifecycleEnvelope;
+use crate::acp::acp_client::pre_assignment::CarriedPrompts;
 use crate::acp::acp_client::rate_limit::take_rate_limit_from_captured_rejection;
 use crate::acp::acp_client::reset::{
     await_reset_request, ResetRequestError, ResetSessionOutcome, SESSION_RESET_IN_TASK_TIMEOUT,
@@ -64,6 +65,9 @@ pub(super) struct Session {
     /// Steers the adapter handed back unconsumed, run as ordinary turns.
     /// Kept here rather than re-sent on the bounded channel this task drains.
     pub(super) pending_prompts: VecDeque<PromptInput>,
+    /// Accepted before `cmd_rx`; stays shared until popped so a stop or a
+    /// second restart still sees what has not run.
+    pub(super) carried_prompts: CarriedPrompts,
 }
 
 /// A named cancel whose control write failed: the turn is still live, so the
@@ -177,8 +181,16 @@ impl Session {
                     acp_internal_error("native session is not established".into())
                 })?;
             let cancel_deadline = *shared.cancel_deadline.lock().unwrap();
-            // Fallback prompts go first so later messages cannot overtake them.
-            let cmd = match self.pending_prompts.pop_front() {
+            // Carried and fallback prompts go first. They wait while an adopted turn is
+            // outstanding, since sending now would supersede it; new prompts queue behind them.
+            let queued = if shared.adopted_turn_active.load(Ordering::Relaxed) {
+                None
+            } else {
+                self.carried_prompts
+                    .pop_front()
+                    .or_else(|| self.pending_prompts.pop_front())
+            };
+            let cmd = match queued {
                 Some(prompt) => Some(ClientCmd::Prompt(prompt)),
                 None => tokio::select! {
                     biased;
@@ -220,6 +232,16 @@ impl Session {
             };
             match cmd {
                 Some(ClientCmd::Prompt(prompt)) => {
+                    // A replacement worker owns it now.
+                    if shared.pre_assignment.is_handed_off(prompt.token) {
+                        continue;
+                    }
+                    if shared.adopted_turn_active.load(Ordering::Relaxed)
+                        && (!self.carried_prompts.is_empty() || !self.pending_prompts.is_empty())
+                    {
+                        self.defer_to_carrier(prompt);
+                        continue;
+                    }
                     if self.run_prompt(prompt).await? {
                         break;
                     }
@@ -345,6 +367,17 @@ impl Session {
         Ok(())
     }
 
+    /// Moves a prompt queued behind the adopted turn to the shared carrier, so a
+    /// second restart still sees it. Tokens are per client, so it loses its own.
+    fn defer_to_carrier(&mut self, mut prompt: PromptInput) {
+        prompt.token = 0;
+        let mut deferred: Vec<_> = self.pending_prompts.drain(..).collect();
+        deferred.push(prompt);
+        if let Err(deferred) = self.carried_prompts.try_extend(deferred) {
+            self.pending_prompts.extend(deferred);
+        }
+    }
+
     /// Ends an adopted turn with the runner's reported outcome. Returns `false`
     /// when the turn was already superseded, ended or claimed elsewhere.
     async fn finish_adopted_turn(
```

**File**: `src/acp/acp_client/connection/establish.rs` (modified, +4/-0)
```diff
@@ -35,6 +35,7 @@ use crate::acp::acp_client::control::{establish_session_v3, DaemonControlClient}
 use crate::acp::acp_client::errors::{acp_internal_error, AcpError, IncompatibleAgentError};
 use crate::acp::acp_client::handshake::{build_initialize_request, should_fork};
 use crate::acp::acp_client::lifecycle::LifecycleEnvelope;
+use crate::acp::acp_client::pre_assignment::CarriedPrompts;
 use crate::acp::acp_client::session_identity::ordered_session_request;
 
 /// Fully silent grace after reattaching to an in-flight turn.
@@ -106,6 +107,7 @@ pub(super) struct EstablishCtx {
     pub(super) agent_cwd: PathBuf,
     pub(super) cmd_rx: mpsc::Receiver<ClientCmd>,
     pub(super) lifecycle_rx: mpsc::Receiver<LifecycleEnvelope>,
+    pub(super) carried_prompts: CarriedPrompts,
 }
 
 /// Whether the agent is proxied, or why its hello is unacceptable. A launched
@@ -305,6 +307,7 @@ pub(super) async fn establish(
         cmd_rx: ctx.cmd_rx,
         lifecycle_rx: ctx.lifecycle_rx,
         pending_prompts: VecDeque::new(),
+        carried_prompts: ctx.carried_prompts,
     };
     session.acp_session_id = match ctx.mode {
         ConnectMode::Resume { acp_session_id, .. } => {
@@ -613,6 +616,7 @@ impl Session {
                     );
                     self.channels =
                         SessionChannels::new(resp.modes.as_ref(), resp.config_options.as_deref());
+                    self.shared.pre_assignment.mark_assigned();
                     self.shared
                         .emit(Event::AcpSessionAssigned {
                             acp_session_id: stored.clone(),
```

**File**: `src/acp/acp_client/connection/mod.rs` (modified, +33/-1)
```diff
@@ -41,6 +41,7 @@ use super::errors::{acp_internal_error, AcpError};
 use super::fs_handlers::{handle_read_text_file, handle_write_text_file};
 use super::pending::PendingResponders;
 use super::permission_handlers::{handle_elicitation_request, handle_permission_request};
+use super::pre_assignment::{CarriedPrompts, PreAssignment};
 use super::rate_limit::{
     captured_rate_limit_reset, classify_rate_limit_error, classify_rate_limit_from_message,
 };
@@ -92,6 +93,8 @@ pub(super) struct ConnectionParams {
     pub(super) state: Arc<SessionState>,
     pub(super) cancellation: tokio_util::sync::CancellationToken,
     pub(super) shutdown: tokio_util::sync::CancellationToken,
+    pub(super) pre_assignment: Arc<PreAssignment>,
+    pub(super) carried_prompts: CarriedPrompts,
 }
 
 /// Handlers compute an answer without knowing whether the request arrived over
@@ -165,6 +168,8 @@ pub(super) async fn run_connection_task<W, R>(
         state,
         cancellation,
         shutdown,
+        pre_assignment,
+        carried_prompts,
     } = params;
     let label = resources.label.clone();
     let (lifecycle_tx, lifecycle_rx) = mpsc::channel(128);
@@ -200,6 +205,7 @@ pub(super) async fn run_connection_task<W, R>(
         resources.sandbox.as_ref(),
         ingress.clone(),
         claude_home,
+        pre_assignment,
     ));
     let ready_tx = Arc::new(Mutex::new(Some(ready_tx)));
 
@@ -420,6 +426,13 @@ pub(super) async fn run_connection_task<W, R>(
     );
 
     let control_for_report = control.clone();
+    let reattaching = matches!(
+        &mode,
+        ConnectMode::Resume {
+            live_recovery: Some(_),
+            ..
+        }
+    );
     let establish_ctx = establish::EstablishCtx {
         shared: shared.clone(),
         control: control.clone(),
@@ -437,6 +450,7 @@ pub(super) async fn run_connection_task<W, R>(
         agent_cwd: resources.agent_cwd(),
         cmd_rx,
         lifecycle_rx,
+        carried_prompts: carried_prompts.clone(),
     };
     let result = builder
         .connect_with(
@@ -462,8 +476,26 @@ pub(super) async fn run_connection_task<W, R>(
         )
         .await;
 
-    let control_lost = control_for_report.is_some_and(|control| control.lost());
+    let control_lost = control_for_report
+        .as_ref()
+        .is_some_and(|control| control.lost());
+    // The drain retries a reattach attempt that never established, so the
+    // shared prompts stay for it; once established, nothing else settles them.
+    let reattach_retried = reattaching && shared.ingress.current().is_none();
     if let Err(e) = &result {
+        let spawn_pending = ready_tx.lock().await.is_some();
+        // A failed spawn is the restart handler's to report, and an
+        // unestablished reattach attempt leaves the shared prompts to the
+        // drain. Otherwise the prompts this worker never ran end their turn
+        // here, once, before the error's own Stopped so that one stays last.
+        if !spawn_pending && !control_lost && !reattach_retried && carried_prompts.clear() {
+            let _ = shared
+                .event_tx
+                .send(Event::Stopped {
+                    reason: "user_stopped".into(),
+                })
+                .await;
+        }
         report_connection_error(e, &shared, &ready_tx, control_lost).await;
     } else {
         info!(target: "acp.protocol", session = %label, "ACP connection task ended cleanly");
```

**File**: `src/acp/acp_client/connection/notifications.rs` (modified, +7/-0)
```diff
@@ -20,6 +20,7 @@ use crate::acp::acp_client::between_prompt::BetweenPromptTracker;
 use crate::acp::acp_client::lifecycle::{
     forward_lifecycle_signals, LifecycleEnvelope, LifecycleSignal, TerminalClaim,
 };
+use crate::acp::acp_client::pre_assignment::PreAssignment;
 use crate::acp::acp_client::rate_limit::{record_rate_limit_report, AgentTurnText};
 use crate::acp::acp_client::session_identity::SessionIngress;
 use crate::acp::acp_client::session_sandbox::SessionSandbox;
@@ -107,6 +108,8 @@ pub(super) struct Shared {
     /// The agent closed the transport, as opposed to any other connection error.
     pub(super) transport_closed: AtomicBool,
     claude_home: Option<std::path::PathBuf>,
+    /// Marked assigned right before each `AcpSessionAssigned`.
+    pub(super) pre_assignment: Arc<PreAssignment>,
 }
 
 impl Shared {
@@ -121,6 +124,7 @@ impl Shared {
         sandbox: Option<&SessionSandbox>,
         ingress: Arc<SessionIngress>,
         claude_home: Option<std::path::PathBuf>,
+        pre_assignment: Arc<PreAssignment>,
     ) -> Self {
         // A sandboxed session's sub-agent transcripts live in the container.
         let bg_transcript_source = match sandbox {
@@ -167,6 +171,7 @@ impl Shared {
             aoe: AoeIngress::default(),
             transport_closed: AtomicBool::new(false),
             claude_home,
+            pre_assignment,
         }
     }
 
@@ -273,6 +278,7 @@ impl Shared {
     ) -> Result<(), agent_client_protocol::Error> {
         let _guard = self.ingress.fence.lock().await;
         let replay = self.ingress.finish(Some(id.clone()))?;
+        self.pre_assignment.mark_assigned();
         self.emit(Event::AcpSessionAssigned {
             acp_session_id: id.0.to_string(),
         })
@@ -705,6 +711,7 @@ mod tests {
             None,
             Arc::new(SessionIngress::new(Some(SessionId::from("native")))),
             None,
+            Arc::new(PreAssignment::new(false)),
         );
         (shared, event_rx)
     }
```

**File**: `src/acp/acp_client/connection/subagents.rs` (modified, +6/-0)
```diff
@@ -478,6 +478,7 @@ mod tests {
     use super::super::notifications::now_ms;
     use super::*;
     use crate::acp::acp_client::lifecycle::LifecycleSignal;
+    use crate::acp::acp_client::pre_assignment::PreAssignment;
     use crate::acp::acp_client::session_identity::SessionIngress;
     use crate::acp::acp_client::SessionState;
     use crate::acp::agent_profiles::CLAUDE;
@@ -548,6 +549,7 @@ mod tests {
             None,
             ingress.clone(),
             None,
+            Arc::new(PreAssignment::new(false)),
         );
         (ingress, shared, events)
     }
@@ -638,6 +640,7 @@ mod tests {
             None,
             ingress.clone(),
             None,
+            Arc::new(PreAssignment::new(false)),
         );
         shared.prompt_epoch.store(1, Ordering::Relaxed);
         shared
@@ -882,6 +885,7 @@ mod tests {
             None,
             ingress.clone(),
             None,
+            Arc::new(PreAssignment::new(false)),
         );
         let update = |capabilities: serde_json::Value| {
             serde_json::json!({
@@ -1009,6 +1013,7 @@ mod tests {
                 None,
                 ingress.clone(),
                 None,
+                Arc::new(PreAssignment::new(false)),
             );
             shared.prompt_epoch.store(1, Ordering::Relaxed);
             feed(
@@ -1163,6 +1168,7 @@ mod tests {
                 None,
                 ingress.clone(),
                 None,
+                Arc::new(PreAssignment::new(false)),
             ));
             shared.prompt_epoch.store(1, Ordering::Relaxed);
             for frame in setup {
```

**File**: `src/acp/acp_client/connection/tests.rs` (modified, +1222/-0)
```diff
@@ -132,6 +132,8 @@ async fn cancel_under_flood() {
         winner: Some(winner_tx),
     });
     let params = ConnectionParams {
+        pre_assignment: Arc::new(PreAssignment::new(false)),
+        carried_prompts: Default::default(),
         claude_home: None,
         shutdown: tokio_util::sync::CancellationToken::new(),
         cancellation: tokio_util::sync::CancellationToken::new(),
@@ -231,6 +233,286 @@ async fn cancel_under_flood() {
     let _ = tokio::join!(flood, agent, connection);
 }
 
+/// A reattach that adopts a turn already running on the runner settles it
+/// before the carried prompt behind it is sent, which would supersede it. A
+/// new prompt sent meanwhile queues behind the carried one.
+#[tokio::test]
+async fn a_carried_prompt_waits_for_the_adopted_turn_to_settle() {
+    adopted_turn_with_carried_prompt(Scenario::Settle).await;
+}
+
+/// A prompt queued behind the adopted turn lives on the shared carrier, so a
+/// second restart that takes it leaves nothing for this worker to send.
+#[tokio::test]
+async fn a_prompt_deferred_during_an_adopted_turn_is_taken_by_a_second_restart() {
+    adopted_turn_with_carried_prompt(Scenario::SecondRestart).await;
+}
+
+/// `send_prompt` puts a prompt behind the adopted turn on the carrier at
+/// acceptance, so a second restart that takes it before the command loop reads
+/// the channel still carries it.
+#[tokio::test]
+async fn a_prompt_accepted_during_an_adopted_turn_is_on_the_carrier_before_the_loop_runs() {
+    adopted_turn_with_carried_prompt(Scenario::AcceptedBeforeLoop).await;
+}
+
+#[derive(Clone, Copy, PartialEq)]
+enum Scenario {
+    Settle,
+    SecondRestart,
+    AcceptedBeforeLoop,
+}
+
+async fn adopted_turn_with_carried_prompt(scenario: Scenario) {
+    let second_restart = scenario != Scenario::Settle;
+    use super::super::lifecycle::TerminalClaim;
+    use crate::acp::control_protocol::{self, ControlBody, PromptOutcome};
+
+    let tmp = tempfile::tempdir().unwrap();
+    let socket = crate::process::worker::control_socket_sibling(&tmp.path().join("s.sock"));
+    let listener = tokio::net::UnixListener::bind(&socket).unwrap();
+    let hello = ControlBody::Hello {
+        control_protocol_version: control_protocol::CONTROL_PROTOCOL_VERSION,
+        session_id: "s-adopted".into(),
+    };
+    let log = Arc::new(std::sync::Mutex::new(Vec::<String>::new()));
+    let (sent_tx, mut sent_rx) = mpsc::unbounded_channel::<()>();
+    let (done_tx, done_rx) = oneshot::channel::<()>();
+    let (peer_tx, peer_rx) = oneshot::channel();
+    let peer = tokio::spawn({
+        let log = Arc::clone(&log);
+        async move {
+            let (peer, _) = listener.accept().await.unwrap();
+            let (mut read, write) = tokio::io::split(peer);
+            let write = Arc::new(tokio::sync::Mutex::new(write));
+            control_protocol::write_frame(&mut *write.lock().await, &hello)
+                .await
+                .unwrap();
+            let _ = peer_tx.send(Arc::clone(&write));
+            let mut started = 0;
+            while let Some(frame) = control_protocol::read_frame(&mut read).await.unwrap() {
+                let reply = match frame {
+                    ControlBody::Initialize { .. } => ControlBody::Initialized {
+                        result: serde_json::json!({
+                            "protocolVersion": 1,
+                            "agentCapabilities": {},
+                            "_meta": {"aoe": {"proxy": {
+                                "plugin_id": "p", "protocol_version": 1, "primitive_schema_version": 3
+                            }}},
+                        }),
+                    },
+                    ControlBody::ResumeSession => ControlBody::SessionReady {
+                        acp_session_id: "native".into(),
+                        result: serde_json::json!({}),
+                        adapter_frames: 0,
+                    },
+                    ControlBody::Prompt { request } => {
+                        let text = request["prompt"][0]["text"].as_str().unwrap().to_owned();
+                        log.lock().unwrap().push(format!("{text} sent"));
+                        let _ = sent_tx.send(());
+                        started += 1;
+                        ControlBody::PromptStarted {
+                            prompt_req_id: started,
+                        }
+                    }
+                    _ => continue,
+                };
+                control_protocol::write_frame(&mut *write.lock().await, &reply)
+                    .await
+                    .unwrap();
+            }
+            let _ = done_rx.await;
+        }
+    });
+    // The runner is mid-turn on the adopted prompt.
+    let prompt_in_flight = Arc::new(AtomicBool::new(true));
+    let (control, crate_side) = super::super::control::connect_runner_control_v3(
+        &socket,
+        "s-adopted".into(),
+        Arc::new(TerminalClaim::new()),
+        prompt_in
```

---

### Incident Patch 2: `7f8c6d10` (2026-12-07)
**Commit Message**: fix(acp): bound WS replay and report a cursor outside retained history (#6206)

* fix(web): recover from a replay cursor the daemon no longer retains

A lost forward replay or a cursor_outside_retained_history frame now resets
state, reloads the tail once and adopts the daemon head as the cursor
instead of leaving the transcript flagged lagged on a stale cursor.

Refs #6127

Co-Authored-By: Claude Sonnet 5.5 <[REDACTED_EMAIL]>

* fix(acp): bound WS replay and report a cursor outside retained history

The WS connect drain and the lag rebuild read the whole log into one Vec.
They now fold page by page. A cursor below the retained window or ahead of
the head gets one cursor_outside_retained_history frame before the
snapshot, and the REST replay reports lost for the same cursors through a
shared helper.

Refs #6127

Co-Authored-By: Claude Sonnet 5.5 <[REDACTED_EMAIL]>

* fix(acp): judge cursor validity from the lowest unpinned retained seq

Pinned rows survive pruning, so the lowest stored seq hid a pruned gap and a
stale cursor was reported valid. Both the WS frame and REST lost now use one
replay floor that skips pinned rows.

Refs #6127

Co-Authored-By: Claude Sonnet 5.5 <[REDACTED_

**File**: `docs/development/internals/structured-view.md` (modified, +13/-0)
```diff
@@ -117,6 +117,19 @@ only still-open tools once. Turn endings discard orphaned output; metadata
 alone does not reopen completed or elicited tools. After broadcast lag, both
 projections rebuild from retained history before processing queued frames.
 
+A non-zero `since` outside the retained window makes the daemon send one
+`cursor_outside_retained_history` frame (`since`, `lowest_seq`,
+`highest_seq`) before `reduced_state`; the snapshot is rebuilt from retained
+rows.
+When a replay ends incomplete, the frame has `lowest_seq: null` and
+`highest_seq` is the last forwarded seq, which can be below the session
+head. Clients treat both shapes the same: reset and resync.
+The native client resets its cursor and transcript, then applies the rebuilt
+snapshot. The web client ignores `highest_seq`: it drops its cursor, reloads
+the tail once over HTTP and resumes from the head that reload returns. It holds
+the rebuilt snapshot as a fallback used only if the tail reload fails, and
+queues live updates until the tail commits.
+
 Trash inspection orders unfinished snapshots by their first content event rather
 than tool start order. Replacement snapshots keep that order. Turn endings move
 orphan snapshots into read-only history without inventing stopped rows or feeding
```

**File**: `src/acp/client/ws.rs` (modified, +21/-0)
```diff
@@ -75,6 +75,10 @@ pub enum WsMessage {
     /// Consumer should drop local reducer state and call
     /// `HttpClient::replay(since=last_seq)` to rehydrate.
     Lagged,
+    /// The reconnect cursor lies outside the retained history. The snapshots
+    /// that follow rebuild the view from the retained rows, so the consumer
+    /// must reset its cursor and rows before applying them.
+    CursorOutsideRetainedHistory,
     /// Connect (and reconnect) snapshot of the server-folded transcript
     /// rows. The consumer reconciles these into its row buffer by id, so an
     /// overlap with an initial `?view=rows` replay is idempotent.
@@ -421,6 +425,9 @@ fn parse_text(raw: &str) -> Result<Option<WsMessage>, WsError> {
         let kind = kind.unwrap_or(serde_json::Value::Null);
         match kind.as_str() {
             Some("lagged") => return Ok(Some(WsMessage::Lagged)),
+            Some("cursor_outside_retained_history") => {
+                return Ok(Some(WsMessage::CursorOutsideRetainedHistory))
+            }
             // App-level keepalive (#2287).
             Some("heartbeat") => return Ok(None),
             // Server-folded transcript rows (Tier 4). The connect snapshot
@@ -578,6 +585,7 @@ mod tests {
     #[derive(Debug)]
     enum Expect {
         Lagged,
+        CursorLost,
         Ignored,
         ParseError,
     }
@@ -587,6 +595,15 @@ mod tests {
         let cases = [
             // Ring buffer evicted events; consumer must rehydrate.
             (r#"{"kind":"lagged"}"#, Expect::Lagged),
+            // Reconnect cursor outside the retained history; both shapes.
+            (
+                r#"{"kind":"cursor_outside_retained_history","since":20,"lowest_seq":5,"highest_seq":8}"#,
+                Expect::CursorLost,
+            ),
+            (
+                r#"{"kind":"cursor_outside_retained_history","since":20,"lowest_seq":null,"highest_seq":8}"#,
+                Expect::CursorLost,
+            ),
             // Keepalive: no consumer-visible state, must not wake the
             // consumer and must not read as a dropped socket.
             (r#"{"kind":"heartbeat"}"#, Expect::Ignored),
@@ -612,6 +629,10 @@ mod tests {
                     matches!(got, Ok(Some(WsMessage::Lagged))),
                     "{raw}: expected Lagged, got {got:?}"
                 ),
+                Expect::CursorLost => assert!(
+                    matches!(got, Ok(Some(WsMessage::CursorOutsideRetainedHistory))),
+                    "{raw}: expected CursorOutsideRetainedHistory, got {got:?}"
+                ),
                 Expect::Ignored => assert!(
                     matches!(got, Ok(None)),
                     "{raw}: expected to be ignored, got {got:?}"
```

**File**: `src/acp/event_store/mod.rs` (modified, +12/-1)
```diff
@@ -25,7 +25,7 @@ use crate::events;
 pub use account_limits::{AccountState, WindowLimit};
 pub use attachments::AttachmentBlob;
 pub use rate_limit::{RateLimitPark, ResetProvenance};
-pub use replay::ReplayPage;
+pub use replay::{cursor_evicted, cursor_outside_retained, ReplayPage, ReplaySnapshot};
 pub use search::ContentHit;
 pub use turns::{CompletedTurn, TerminalRepairProbe, UnresolvedBackgroundAgentLaunch};
 
@@ -99,6 +99,8 @@ pub struct EventStore {
     revision: AtomicU64,
     #[cfg(test)]
     retained_read_gate: Mutex<Option<test_support::RetainedReadGate>>,
+    #[cfg(test)]
+    floor_fails: std::sync::atomic::AtomicBool,
     #[cfg(any(test, debug_assertions))]
     _temp_directory: Option<tempfile::TempDir>,
 }
@@ -178,6 +180,8 @@ impl EventStore {
             revision: AtomicU64::new(0),
             #[cfg(test)]
             retained_read_gate: Mutex::new(None),
+            #[cfg(test)]
+            floor_fails: std::sync::atomic::AtomicBool::new(false),
             #[cfg(any(test, debug_assertions))]
             _temp_directory: None,
         })
@@ -242,6 +246,13 @@ impl EventStore {
             .unwrap();
     }
 
+    /// Make the replay floor read fail while the bounds and row scans keep working.
+    #[cfg(test)]
+    pub(crate) fn test_fail_floor_reads(&self) {
+        self.floor_fails
+            .store(true, std::sync::atomic::Ordering::SeqCst);
+    }
+
     /// Append one event (a duplicate seq is ignored), then prune past the retention cap.
     pub fn record(&self, session_id: &str, seq: u64, event: &Event) -> Result<()> {
         let json = serde_json::to_string(event)
```

**File**: `src/acp/event_store/replay.rs` (modified, +278/-21)
```diff
@@ -20,6 +20,35 @@ pub struct ReplayPage {
     pub lowest_seq: Option<u64>,
 }
 
+/// True when the cursor predates the replay floor: events it missed were evicted.
+pub fn cursor_evicted(since: u64, floor: Option<u64>) -> bool {
+    floor.is_some_and(|lo| since < lo.saturating_sub(1))
+}
+
+/// True when a forward cursor cannot resume from the retained rows: it is evicted or
+/// past the head. An empty store only accepts 0.
+pub fn cursor_outside_retained(since: u64, floor: Option<u64>, highest_seq: u64) -> bool {
+    match floor {
+        None => since != 0,
+        Some(_) => cursor_evicted(since, floor) || since > highest_seq,
+    }
+}
+
+/// A replay page with the replay floor read in the same snapshot, so retention cannot move
+/// between the rows, the head and the floor.
+pub struct ReplaySnapshot {
+    pub page: ReplayPage,
+    /// Lowest seq a forward cursor can resume from; see `events::replay_floor`.
+    pub floor: Option<u64>,
+}
+
+impl std::ops::Deref for ReplaySnapshot {
+    type Target = ReplayPage;
+    fn deref(&self) -> &ReplayPage {
+        &self.page
+    }
+}
+
 impl EventStore {
     /// All events with `seq < before`, oldest first.
     pub fn replay_before(&self, session_id: &str, before: u64) -> Vec<(u64, Event)> {
@@ -74,6 +103,35 @@ impl EventStore {
         page
     }
 
+    /// Like `replay_page`, with the replay floor from the same snapshot. A failed read is an
+    /// error, not an empty page.
+    pub fn replay_page_with_floor(
+        &self,
+        session_id: &str,
+        since: u64,
+        limit: Option<usize>,
+    ) -> rusqlite::Result<ReplaySnapshot> {
+        let (page, floor) = self.try_page_with(
+            session_id,
+            SeqBound::After(since),
+            Order::Asc,
+            limit,
+            |conn| {
+                #[cfg(test)]
+                if self.floor_fails.load(std::sync::atomic::Ordering::SeqCst) {
+                    return Err(rusqlite::Error::InvalidQuery);
+                }
+                events::replay_floor(
+                    conn,
+                    &self.schema,
+                    session_id,
+                    super::RETENTION_PINNED_EVENT_DISCRIMINANTS,
+                )
+            },
+        )?;
+        Ok(ReplaySnapshot { page, floor })
+    }
+
     /// Up to `limit` events closest below `before`, oldest first. When older
     /// events remain, a leading partial turn is trimmed so pages start on a
     /// user turn boundary.
@@ -121,8 +179,8 @@ impl EventStore {
         before: Option<u64>,
         limit: usize,
         expected_identity: Option<&str>,
-    ) -> anyhow::Result<Option<(ReplayPage, String)>> {
-        let (rows, highest_seq, lowest_seq, identity) = {
+    ) -> anyhow::Result<Option<(ReplaySnapshot, String)>> {
+        let (rows, highest_seq, lowest_seq, floor, identity) = {
             let mut conn = self.read_conn();
             let tx = conn.transaction()?;
             let identity = super::identity::read(&tx, session_id)?;
@@ -143,6 +201,12 @@ impl EventStore {
             )?;
             let highest_seq = highest.map(u64::try_from).transpose()?.unwrap_or(0);
             let lowest_seq = lowest.map(u64::try_from).transpose()?;
+            let floor = events::replay_floor(
+                &tx,
+                &self.schema,
+                session_id,
+                super::RETENTION_PINNED_EVENT_DISCRIMINANTS,
+            )?;
             let (comparison, order, cursor) = match before {
                 Some(before) if before > i64::MAX as u64 => ("<=", "DESC", before),
                 Some(before) => ("<", "DESC", before),
@@ -165,7 +229,7 @@ impl EventStore {
                 found.collect::<rusqlite::Result<Vec<_>>>()?
             };
             tx.commit()?;
-            (rows, highest_seq, lowest_seq, identity)
+            (rows, highest_seq, lowest_seq, floor, identity)
         };
         #[cfg(test)]
         self.pause_retained_read(
@@ -177,12 +241,15 @@ impl EventStore {
             events.reverse();
         }
         Ok(Some((
-            ReplayPage {
-                events,
-                last_scanned_seq,
-                has_more,
-                highest_seq,
-                lowest_seq,
+            ReplaySnapshot {
+                page: ReplayPage {
+                    events,
+                    last_scanned_seq,
+                    has_more,
+                    highest_seq,
+                    lowest_seq,
+                },
+                floor,
             },
             identity,
         )))
@@ -195,28 +262,52 @@ impl EventStore {
         order: Order,
         limit: Option<usize>,
     ) -> ReplayPage {
+        self.try_page_with(session_id, bound, order, limit, |_| Ok(()))
+            .map(|(page, ())| page)
+            .unwrap_or_else(|e| {
+                warn!(target: "acp.event_store", "replay page for {session_id}: {e}");
+                ReplayPage {
+                    events: Vec::
```

**File**: `src/acp/protocol.rs` (modified, +2/-2)
```diff
@@ -204,8 +204,8 @@ pub struct ReplayQuery {
 pub struct ReplayResponse {
     /// Frames the client missed, in publish order.
     pub frames: Vec<AcpBroadcastFrame>,
-    /// True when the requested `since` predates what's still in the
-    /// buffer (the client missed events that have since been evicted).
+    /// True only when `since` predates the retained history (events were
+    /// evicted). A cursor past the head is not lost.
     pub lost: bool,
     /// Highest seq the buffer has seen, even if it's been evicted.
     pub highest_seq: u64,
```

**File**: `src/cli/acp.rs` (modified, +3/-1)
```diff
@@ -1191,7 +1191,6 @@ async fn status(session: &str, json: bool) -> Result<()> {
             "session_id": session,
             "highest_seq": probe.highest_seq,
             "lowest_seq": probe.lowest_seq,
-            "lost": probe.lost,
             "daemon_source": format!("{:?}", endpoint.source),
         });
         println!("{}", serde_json::to_string_pretty(&blob)?);
@@ -1347,6 +1346,9 @@ async fn tail(session: &str, since: u64) -> Result<()> {
             Ok(WsMessage::Lagged) => {
                 eprintln!("warning: ring buffer lagged; some events lost. Refetch with `aoe acp history <session>`.");
             }
+            Ok(WsMessage::CursorOutsideRetainedHistory) => {
+                eprintln!("warning: cursor outside retained history; some events lost.");
+            }
             Ok(WsMessage::TranscriptSnapshot(_))
             | Ok(WsMessage::TranscriptDelta { .. })
             | Ok(WsMessage::ReducedState { .. }) => {}
```

**File**: `src/events/mod.rs` (modified, +92/-47)
```diff
@@ -353,6 +353,7 @@ pub fn prune_retention(
     }
 }
 
+/// `try_scan` that logs a failure and returns no rows.
 pub fn scan(
     conn: &Connection,
     schema: &Schema,
@@ -361,6 +362,21 @@ pub fn scan(
     order: Order,
     limit: Option<usize>,
 ) -> Vec<(u64, String)> {
+    try_scan(conn, schema, topic, bound, order, limit).unwrap_or_else(|e| {
+        warn!(target: "events", "scan for {topic}: {e}");
+        Vec::new()
+    })
+}
+
+/// A row-level error fails the page: a partial page would break the caller's cursor arithmetic.
+pub fn try_scan(
+    conn: &Connection,
+    schema: &Schema,
+    topic: &str,
+    bound: SeqBound,
+    order: Order,
+    limit: Option<usize>,
+) -> rusqlite::Result<Vec<(u64, String)>> {
     // Clamp before the cast so a `u64::MAX` cursor does not wrap negative.
     let (predicate, mut values) = match bound {
         SeqBound::After(v) => ("seq > ?", vec![v]),
@@ -379,13 +395,7 @@ pub fn scan(
          WHERE session_id = ? AND {predicate}
          ORDER BY seq {order_sql}{limit_sql}"
     );
-    let mut stmt = match conn.prepare(&sql) {
-        Ok(s) => s,
-        Err(e) => {
-            warn!(target: "events", "prepare scan for {topic}: {e}");
-            return Vec::new();
-        }
-    };
+    let mut stmt = conn.prepare(&sql)?;
     let map_row = |row: &rusqlite::Row| {
         let seq: i64 = row.get(0)?;
         let json: String = row.get(1)?;
@@ -399,56 +409,91 @@ pub fn scan(
             .into_iter()
             .map(|v| Value::Integer(i64::try_from(v).unwrap_or(i64::MAX))),
     );
-    let rows = stmt.query_map(params_from_iter(args), map_row);
-    let rows = match rows {
-        Ok(r) => r,
-        Err(e) => {
-            warn!(target: "events", "query scan for {topic}: {e}");
-            return Vec::new();
-        }
-    };
-    let mut out = Vec::new();
-    for row in rows {
-        match row {
-            Ok(pair) => out.push(pair),
-            Err(e) => warn!(target: "events", "row error: {e}"),
-        }
-    }
-    out
+    let rows = stmt.query_map(params_from_iter(args), map_row)?.collect();
+    rows
 }
 
 pub fn highest_seq(conn: &Connection, schema: &Schema, topic: &str) -> u64 {
-    match conn
-        .query_row(
-            &format!(
-                "SELECT MAX(seq) FROM {} WHERE session_id = ?1",
-                schema.events_table()
-            ),
-            params![topic],
-            |row| row.get::<_, Option<i64>>(0),
-        )
-        .optional()
-    {
-        Ok(Some(Some(max))) => max as u64,
-        _ => 0,
-    }
+    try_highest_seq(conn, schema, topic).unwrap_or(0)
+}
+
+pub fn try_highest_seq(conn: &Connection, schema: &Schema, topic: &str) -> rusqlite::Result<u64> {
+    let max: Option<i64> = conn.query_row(
+        &format!(
+            "SELECT MAX(seq) FROM {} WHERE session_id = ?1",
+            schema.events_table()
+        ),
+        params![topic],
+        |row| row.get(0),
+    )?;
+    Ok(max.map_or(0, |max| max as u64))
 }
 
 pub fn lowest_seq(conn: &Connection, schema: &Schema, topic: &str) -> Option<u64> {
-    match conn
+    try_lowest_seq(conn, schema, topic).unwrap_or(None)
+}
+
+pub fn try_lowest_seq(
+    conn: &Connection,
+    schema: &Schema,
+    topic: &str,
+) -> rusqlite::Result<Option<u64>> {
+    let min: Option<i64> = conn.query_row(
+        &format!(
+            "SELECT MIN(seq) FROM {} WHERE session_id = ?1",
+            schema.events_table()
+        ),
+        params![topic],
+        |row| row.get(0),
+    )?;
+    Ok(min.map(|m| m as u64))
+}
+
+/// Lowest seq a forward cursor can resume from without a gap. Retention keeps pinned rows,
+/// so the first non-pinned row marks where the pruned history ends. Returns 1 when every
+/// seq below it is still stored. When only pinned rows remain it is the lowest stored seq, or
+/// one past the head if the seqs have a hole. Its queries read one snapshot only when the
+/// caller holds a read transaction on `conn`.
+pub fn replay_floor(
+    conn: &Connection,
+    schema: &Schema,
+    topic: &str,
+    pinned_prefixes: &[&str],
+) -> rusqlite::Result<Option<u64>> {
+    let events = schema.events_table();
+    let (clauses, patterns) = not_like_clauses(pinned_prefixes);
+    let mut bind: Vec<Value> = vec![Value::Text(topic.to_owned())];
+    bind.extend(patterns.into_iter().map(Value::Text));
+    let first_unpinned: Option<i64> = conn
         .query_row(
             &format!(
-                "SELECT MIN(seq) FROM {} WHERE session_id = ?1",
-                schema.events_table()
+                "SELECT seq FROM {events} WHERE session_id = ? {clauses} ORDER BY seq LIMIT 1"
             ),
-            params![topic],
-            |row| row.get::<_, Option<i64>>(0),
+            params_from_iter(bind),
+            |row| row.get(0),
         )
-        .optional()
-    {
-        Ok(Some(Some(m))) => Some(m as u64),
-        _ => None,
-    }
+        .optional()?;
+    let Some(first) = first_unpi
```

**File**: `src/server/acp_ws.rs` (modified, +998/-71)
```diff
@@ -17,11 +17,15 @@ use tracing::{debug, warn};
 /// WebSocket close code 1001 ("going away").
 const CLOSE_CODE_GOING_AWAY: u16 = 1001;
 
+use super::pane::CLOSE_CODE_TRY_AGAIN_LATER;
 use super::{AcpBroadcastFrame, AppState};
 use crate::acp::state::{projects_control_state, AcpSessionId, AcpState, AgentName, Event};
 use crate::acp::transcript::TranscriptModel;
 use crate::daemon::RUNTIME_PROTOCOL_VERSION;
 
+/// Rows per replay read, so a long history never sits in memory at once.
+const REPLAY_PAGE_ROWS: usize = 512;
+
 /// Cadence at which the server emits an application-level Ping.
 const PING_INTERVAL: Duration = Duration::from_secs(30);
 
@@ -161,16 +165,22 @@ async fn handle(
     };
 
     // Replay events newer than `since` immediately on connect.
-    let replay_count = drain_replay_into_socket(
-        &mut socket,
-        &state,
+    let mut drain = ReplayDrain::new(
+        Arc::clone(&state.acp_event_store),
         &session_id,
         since,
         forward_frames,
-        projection,
-        &mut folds,
-    )
-    .await;
+        seed.clone(),
+    );
+    drain.report_cursor = since != 0;
+    let Some((replay_count, loss_reported)) =
+        drain_replay_into_socket(&mut socket, drain, projection, &mut folds).await
+    else {
+        let _ = socket
+            .send(Message::Close(Some(replay_incomplete_close())))
+            .await;
+        return;
+    };
     // Carried out of `folds` so the live loop can keep the control fold
     // idempotent against the drain/broadcast overlap.
     let mut last_applied_seq = folds.last_applied_seq;
@@ -190,6 +200,7 @@ async fn handle(
     let mut last_pong_at = Instant::now();
 
     let mut shutting_down = false;
+    let mut replay_incomplete = false;
     loop {
         select! {
             _ = shutdown.cancelled() => {
@@ -302,24 +313,25 @@ async fn handle(
                             seed.0.clone(),
                             seed.1.clone(),
                         );
-                        let store = Arc::clone(&state.acp_event_store);
-                        let session_for_read = session_id.clone();
-                        let entries = tokio::task::spawn_blocking(move || {
-                            store.replay_from(&session_for_read, 0)
-                        })
-                        .await
-                        .unwrap_or_else(|error| {
-                            warn!(target: "acp.ws", %error, "replay rebuild task failed");
-                            Vec::new()
-                        });
                         let mut rebuilt_transcript = TranscriptModel::new();
                         let mut folds = ConnectionFolds {
                             reduced: &mut rebuilt,
                             transcript: &mut rebuilt_transcript,
                             cold: &mut cold,
                             last_applied_seq: 0,
                         };
-                        fold_connect_history(entries, since, &mut folds, false);
+                        let mut drain = ReplayDrain::new(
+                            Arc::clone(&state.acp_event_store),
+                            &session_id,
+                            if loss_reported { 0 } else { since },
+                            false,
+                            seed.clone(),
+                        );
+                        while drain.next_page(&mut folds).await.is_some() {}
+                        if drain.incomplete {
+                            replay_incomplete = true;
+                            break;
+                        }
                         let highest = folds.last_applied_seq;
                         reduced = rebuilt;
                         transcript = rebuilt_transcript;
@@ -341,7 +353,7 @@ async fn handle(
                         if !send_transcript_snapshot(
                             &mut socket,
                             &session_id,
-                            highest.max(since),
+                            highest,
                             &transcript,
                         )
                         .await
@@ -361,65 +373,270 @@ async fn handle(
             code: CLOSE_CODE_GOING_AWAY,
             reason: "server shutdown".into(),
         })
+    } else if replay_incomplete {
+        Some(replay_incomplete_close())
     } else {
         None
     };
     let _ = socket.send(Message::Close(close_frame)).await;
 }
 
-/// Read every stored event for `session_id` with `seq > since` out of the disk-backed event
-/// store, fold it into both projections, and (unless the client opted out with `frames=0`)
-/// forward it to the socket as an `AcpBroadcastFrame`.
-async fn drain_replay_into_socket(
-    socket: &mut WebSocket,
-    state: &AppState,
-    session_id: &str,
+/// Close frame telling the client to reconnect and replay again.
+fn replay_incomplete_close() -> CloseFrame {
+    CloseFrame {
+        code: CLOSE_CODE_TRY_AGAIN_LATER,
+        reason: "replay 
```

---

### Incident Patch 3: `caeb0c2f` (2026-12-07)
**Commit Message**: feat(tui): a one-question welcome, and Enter opens live mode for everyone (Open a Session with: Tmux switches back) (#6319)

* feat(tui): one welcome screen that starts the first session or hands off to the web

The first `aoe` opens one welcome screen instead of the six-page intro:
what to get done first, and whether to work in the terminal or the
browser. Hook approval, folder trust (terminal), agent installs
(browser) and telemetry are one unticked line each, so the first
session is not stopped by a later dialog.

- Terminal: the new-session form opens with the goal as its prompt and
  the agent it will preselect, a project's own agent included.
- Browser: aoe starts the dashboard on loopback (or reuses a running
  one) and opens the web setup on its First session step, with the goal
  and folder carried over through the shared setup record.
- Answers are saved when given; quitting before answering brings the
  welcome back.
- tests/e2e/welcome.rs replaces the e2e test of the old intro.
- Copy follows the software factory wording from #6281.

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

* fix(tui): a two-line telemetry prompt that never opens before the welcome

- The tel

**File**: `.claude/skills/record-pr-demo/TECHNIQUES.md` (modified, +1/-1)
```diff
@@ -106,7 +106,7 @@ await prep(async () => {
 Each browser connection to ttyd starts a fresh `aoe`, so everything the TUI replays on start shows in the clip.
 
 - Install with `brew install ttyd` (`/opt/homebrew/bin/ttyd` on macOS). Start it from the shell that exported the isolated env (`XDG_CONFIG_HOME`, `AOE_TMUX_SOCKET`, `CLAUDE_CONFIG_DIR`): it passes its environment to `aoe`. On macOS set `LANG=en_US.UTF-8` so glyphs render. `-t rendererType=dom` makes the screen text, so scripts can assert on it. `launch()` uses a 1280x800 viewport; `fontSize=15` shows Home with its preview at that size.
-- Replayed notices show in the clip. If the Welcome walkthrough shows, press Escape once in an unrecorded connection (open `http://127.0.0.1:7683` in a plain browser, sign in as `demo` with `$TTYD_PW`, and do not record that page). "Prompt not delivered" modals replay once per old session that missed its prompt: connect the same way and press Enter until none show, and have the clip script dismiss any left before its first caption. To remove the old sessions, first check `echo $XDG_CONFIG_HOME` and that `aoe list` shows only scene sessions, then `aoe rm --purge <id>`; add `--delete-worktree` to also remove a managed worktree, which is kept by default.
+- Replayed notices show in the clip. If the first-run welcome shows, press Escape once in an unrecorded connection (open `http://127.0.0.1:7683` in a plain browser, sign in as `demo` with `$TTYD_PW`, and do not record that page). "Prompt not delivered" modals replay once per old session that missed its prompt: connect the same way and press Enter until none show, and have the clip script dismiss any left before its first caption. To remove the old sessions, first check `echo $XDG_CONFIG_HOME` and that `aoe list` shows only scene sessions, then `aoe rm --purge <id>`; add `--delete-worktree` to also remove a managed worktree, which is kept by default.
 - Keys go where the selection is. Enter on a session row attaches it, and keys then reach the agent. Move the selection first (`End` selects the last row in your scene, such as Suggested) and check `innerText` after each key instead of sleeping.
 - Claude Code's own terminal dialogs (folder trust, project MCP approval) can block a typed prompt. Use a Structured view for the start: the `Structured:` row of the New session dialog (its default comes from the suggestion's kind preset), or `aoe add --structured-view`. It needs the Claude ACP adapter: run `aoe acp doctor` first (`aoe acp doctor --fix` installs it), or the session falls back to a terminal view and the dialogs return.
 - Captions cover the key-hint footer; pass `{ top: true }` when a step needs it.
```

**File**: `docs/guides/configuration.md` (modified, +1/-1)
```diff
@@ -38,7 +38,7 @@ A project registry entry can override `worktree.enabled`, `session.smart_rename`
 
 ### `state.toml`
 
-`state.toml` sits alongside `config.toml` and holds global-only runtime/UI bookkeeping, such as the welcome tour, last browse directory, sort order, and dismissed tips and updates. It has no profile or repo layer and is not part of the settings schema. `GET /api/settings` exposes `app_state.*` for read-only compatibility; `PATCH /api/settings` rejects those fields with HTTP 400.
+`state.toml` sits alongside `config.toml` and holds global-only runtime/UI bookkeeping, such as whether the first-run welcome was answered, last browse directory, sort order, and dismissed tips and updates. It has no profile or repo layer and is not part of the settings schema. `GET /api/settings` exposes `app_state.*` for read-only compatibility; `PATCH /api/settings` rejects those fields with HTTP 400.
 
 It also holds the one-time [agent hook approval](#agent-hook-approval), set by `aoe hooks approve` or accepted in the TUI, and hand-editable.
 
```

**File**: `docs/guides/live-mode.md` (modified, +1/-1)
```diff
@@ -4,7 +4,7 @@ Live mode is a "feels attached" alternative to a full tmux attach: the home view
 
 ## Entering and leaving
 
-Press `Tab` on a runnable session, or set live mode as your default so `Enter` and a click drop straight into it. **Open a new Session with** makes new sessions open in live mode without changing what `Enter` does. `Ctrl+Q` always leaves, in a single press, independent of the leader below. The status bar shows a `● LIVE → <session>` banner with the exit chord while you are relayed.
+`Enter` or a double-click on a runnable session drops straight into live mode, and `Tab` attaches its tmux pane instead. Setting **Open a Session with** to Tmux swaps the two keys. **Open a new Session with** picks how new sessions open without changing what `Enter` does. `Ctrl+Q` always leaves, in a single press, independent of the leader below. The status bar shows a `● LIVE → <session>` banner with the exit chord while you are relayed.
 
 Control chords reach the agent: `Ctrl+C` interrupts it rather than quitting AoE, and the banner flashes a brief reminder on each press. To quit AoE, leave live mode first.
 
```

**File**: `docs/guides/suggested-sessions.md` (modified, +1/-1)
```diff
@@ -18,7 +18,7 @@ With no provider installed, the web homepage and the empty `/suggestions` view o
 
 Providers are off until you turn one on, in the setup sheet, in Settings › Suggestions › Sources, or through the API (`PATCH /api/suggestions/prefs` with `provider_enabled`). The sheet turns on each source it installs, and no other. To skip the sheet, install a provider with `aoe plugin install` ([Plugins](../plugins.md)), then turn it on. While every installed provider is off, the homepage section and `/suggestions` say so and offer **Turn it on** (**Turn them on** for several); a read-only dashboard says it can't turn them on.
 
-Suggestions stay off until you set them up. A **New: suggested sessions** tip shows once in the TUI and the dashboard, saying how to turn them on, while every installed provider is off, or while none is installed and a featured plugin offers them. The dashboard walkthrough also has a step on the homepage's Suggested section, skipped when the section is not on the page. The TUI intro's last page lists `S`.
+Suggestions stay off until you set them up. A **New: suggested sessions** tip shows once in the TUI and the dashboard, saying how to turn them on, while every installed provider is off, or while none is installed and a featured plugin offers them. The dashboard walkthrough also has a step on the homepage's Suggested section, skipped when the section is not on the page.
 
 ## Web dashboard
 
```

**File**: `docs/guides/web/dashboard.md` (modified, +2/-0)
```diff
@@ -74,6 +74,8 @@ Individual settings appear under `Settings`: a writable toggle flips inline with
 
 Opening `/` on a writable dashboard sends you to the setup wizard at `/setup` until you finish it or click **Go to dashboard**. Its steps edit the regular settings, so a step shows as done once one of its settings differs from the default, wherever it was changed (the TUI, Settings or a hand-edited `config.toml`), or once you keep its defaults with **Next**. Only the Agents step is required. Worktrees appears once a Project or the first session's folder is a git repository, and Sandbox once a container runtime is on `PATH`, unless you already changed their settings. The last step, **First session**: **Start session** finishes setup and opens the new-session form in the Project you added, on its folder picker when Projects existed before setup, or in a scratch folder when none is set up. While aoe has no approval to write agent hooks, the step says to run `aoe hooks approve` on the computer running aoe; the dashboard cannot grant it. The first session's folder, skips, finishing, leaving early and dismissing the dashboard's **Finish setting up** banner are stored as the `setup_*` keys in `state.toml` (see [Configuration Reference](../configuration.md#statetoml)). Open `/setup` again at any time. Read-only and CityHall dashboards never show it.
 
+The TUI's first-run welcome writes the same record. Picking the browser there starts the dashboard and opens `/setup` on the First session step with the folder already filled in, and finishing or leaving either one ends first run on both.
+
 Once setup is out of the way, an interactive walkthrough highlights the major regions (command bar, sidebar, starting a session, settings, and inside a session the diff panel and composer). Two of its steps open Settings for you: the Worktree tab, explaining the per-session path templates, and the Plugins tab, explaining how to find, install, and trust plugins. Each step lists its keyboard shortcuts and has a **Skip** button.
 
 Completing or skipping the tour records `app_state.has_seen_web_tour` on the server, so it does not relaunch on reload or on another device pointed at the same server. That flag persists in the server's `state.toml` (a sibling of `config.toml`, see [Configuration Reference](../configuration.md#statetoml)); the `GET /api/settings` JSON key is unchanged, still `app_state.has_seen_web_tour`. To replay it, open the overflow menu and choose **Show tutorial**; re-triggering adapts to where you are (dashboard regions, or composer / mode picker / send controls inside a session). It does not auto-launch on touch devices, where it is menu-only.
```

**File**: `docs/quick-start.md` (modified, +3/-1)
```diff
@@ -10,6 +10,8 @@ aoe
 
 `aoe` starts or reuses the local Daemon, which keeps running when you quit; `aoe serve --stop` stops it. If no Daemon can be reached or started, `aoe` exits with the error. If the connection drops later, or a Daemon left over from an upgrade shows as **Outdated**, the TUI says why and `r` retries. Startup and recovery are covered in [Starting the server](guides/web-dashboard.md#starting-the-server).
 
+The first `aoe` opens a welcome screen that asks one thing: whether to work here or in the browser. Here, the new-session form opens next. The browser starts the dashboard and continues in its [setup](guides/web/dashboard.md#first-run-onboarding). Answering or skipping on either surface ends first run on both.
+
 | Key | Action |
 |-----|--------|
 | `n` | New session |
@@ -28,7 +30,7 @@ aoe
 | `q` | Quit |
 | `Ctrl+b d` | Detach from the tmux session |
 
-These are the welcome wizard's defaults. Choosing tmux there, or skipping that page, swaps `Enter` and `Tab`.
+These are the defaults. Setting **Open a Session with** to Tmux in Settings swaps `Enter` and `Tab`.
 
 ## Your first session
 
```

**File**: `docs/structured-view/quickstart.md` (modified, +16/-6)
```diff
@@ -9,14 +9,18 @@ aoe setup
 ```
 
 `aoe setup` prints every setting it wrote, how to undo it, and the session command that fits
-this machine; it starts nothing itself. Where it installed the bundled adapter, that command
-is:
+this machine; it starts nothing itself. Where it installed the bundled adapter and finds no
+other provider key, that command is:
 
 ```bash
 aoe add . --agent aoe-agent --structured-view \
   --model openai-compatible:anthropic/claude-fable-5
 ```
 
+With `ANTHROPIC_API_KEY` set and no gateway key it leaves out `--model`, since the adapter's
+Anthropic default runs on that key, and an `OPENAI_BASE_URL` gateway gets an
+`openai-compatible:<vendor>/<model>` placeholder to fill in.
+
 Two things have to be in place first. The model id is what routes the turn through Otari, so
 a session needs `OTARI_API_KEY` ([Create an Otari account](#create-an-otari-account)
 below); a direct-provider model such as `claude-opus-4-7` uses that provider's key instead,
@@ -35,7 +39,7 @@ default the supervisor would refuse.
 | Detect | Reads what `aoe agents` and `aoe acp doctor` already report: which agents resolve on this machine, and whether the bundled adapter is installed. |
 | Default the agent | Writes `acp.default_agent = "aoe-agent"`, the one adapter AoE ships and maintains, while nothing is saved there. A saved value is kept, and `--agent` is how you change it. An agent `acp.allowed_agents` does not permit is never suggested, saved, or installed. |
 | Default the view | Writes `acp.structured_view = "structured"` while it is still `auto`. `terminal` and `off` are left alone. |
-| Pick the model | Unless a detected `OPENAI_BASE_URL` gateway supplies its own model ids, writes `acp.acp_defaults.aoe-agent.model = "openai-compatible:anthropic/claude-fable-5"` while that agent has no model. Without it the adapter's own default is an Anthropic id your Otari key cannot authenticate. The model is written before a key exists, so exporting `OTARI_API_KEY` afterwards is enough. A model you set for `aoe-agent` is kept. |
+| Pick the model | Unless a detected `OPENAI_BASE_URL` gateway supplies its own model ids or `ANTHROPIC_API_KEY` is set with no gateway key, writes `acp.acp_defaults.aoe-agent.model = "openai-compatible:anthropic/claude-fable-5"` while that agent has no model. Without it the adapter's own default is an Anthropic id your Otari key cannot authenticate. The model is written before a key exists, so exporting `OTARI_API_KEY` afterwards is enough. A model you set for `aoe-agent` is kept, and so is a `pin_model` with no model. |
 | Install the adapter | Offers the bundled `aoe-agent` adapter with consent. It installs into the data dir with bundled Node's npm, exactly as `aoe acp doctor --fix --adapter aoe-agent` does. |
 | Otari guidance | With no gateway credential present, prints the account steps below. Setup never blocks on it. |
 
@@ -114,9 +118,15 @@ a missing key reported. `aoe setup` detects by that rule too, so a lone `OTARI_B
 beside a complete OpenAI pair leaves the pair in charge. Both are per adapter, not per
 session, so they are environment, not settings.
 
-`aoe setup` and the first-run wizard therefore save an Otari model for `aoe-agent` when only
-`OTARI_API_KEY` is present, so the first Structured session reaches Otari without a `--model`
-flag. Any `--model` or picker choice still wins over it.
+`aoe setup`, and the first Structured launch of `aoe-agent` with no model set, therefore save
+an Otari model for `aoe-agent`, so the first Structured session reaches Otari without a
+`--model` flag. Neither saves one when an `OPENAI_BASE_URL` gateway is in charge, when
+`ANTHROPIC_API_KEY` is set with no gateway key (the adapter's Anthropic default runs on it),
+or when `pin_model` is on with no model. Any `--model` or picker choice still wins over it.
+The launch saves it in the Session's profile, so a profile with other credentials detects its
+own. A host launch whose profile has a `before_session` hook gets no Otari model, saved or
+not, since the hook may supply the key: it runs on the adapter's Anthropic default, so set a
+model for `aoe-agent` yourself when the hook supplies an Otari key.
 
 ## Requirements
 
```

**File**: `docs/telemetry.md` (modified, +1/-1)
```diff
@@ -28,7 +28,7 @@ The install id exists only to count distinct installs: a random UUID generated l
 - **TUI**: Settings, System, Telemetry
 - **Web**: Settings, Telemetry, or the one-time consent prompt on first load
 
-New users see a telemetry pane in the first-run walkthrough; anyone who finished that walkthrough before telemetry existed gets a one-time opt-in popup.
+New users answer it in the web setup, or on a one-line prompt at the bottom of the TUI's Home from the launch after first run: `+` shares, `-` declines (or click either), and every other key keeps working. Live mode hides it until you leave. It stays until answered there or in Settings, and it is off until they opt in. Under `DO_NOT_TRACK` the prompt never shows.
 
 Setting `DO_NOT_TRACK` to `1`, `true`, or `yes` suppresses telemetry absolutely: nothing is sent and no install id is generated, whatever the config says. Every surface shows that suppressed state.
 
```

#### Recent Merged Pull Requests:
- **PR #6727** (2026-12-08): test(session): give the tests that read project files their own dir (@klubrake)
- **PR #6726** (2026-12-08): fix(web): retry the unreachable banner in place and track Offline live (@klubrake)
- **PR #6710** (2026-12-08): feat(web): keep a Compose draft per Session terminal, with minimize and discard (@klubrake)
- **PR #6709** (2026-12-08): fix(web): end a scrollbar drag and drop queued notches when the terminal goes inactive (@klubrake)
- **PR #6695** (2026-12-07): feat(web): move the arrow joystick into the bottom row (@klubrake)
- **PR #6689** (2026-12-07): docs: place the free_text_options bullet after the memory regex note (@klubrake)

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

## X. acp): carry prompts accepted before assignment across restart

**RULE**:
When implementing operations in `docs/structured-view/troubleshooting.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in agent-of-empires/agent-of-empires. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `bb8ed75b`: acp): carry prompts accepted before assignment across restart. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `docs/structured-view/troubleshooting.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
- A new session whose agent hasn't started after 30 seconds offers **Restart** on its startup line, which replaces the start in progress. A message you sent while it was starting is delivered once after Restart. If the replacement fails to start, that message is stopped; send it again once the agent is ready.
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
- A new session whose agent hasn't started after 30 seconds offers **Restart** on its startup line, which replaces the start in progress. A message you sent while it was starting is stopped; send it again once the agent is ready.
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `bb8ed75b` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

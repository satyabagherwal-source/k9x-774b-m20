# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: agent-of-empires-agent-of-empires-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "agent-of-empires-agent-of-empires-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-12T13:32:39.252Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-agent-of-empires-agent-of-empires-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [agent-of-empires-agent-of-empires-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-12T13:32:39.252Z`  
> **Learning ID**: `LEARN-EVO-agent-of-empires-agent-of-empires-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: F (Design Intelligence), G (Architecture Intelligence), I (Content & Information Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), D (Research & Knowledge Intelligence), L (Deployment & Operations Intelligence), C (Market & Business Intelligence), J (Search & Distribution Intelligence), B (Product Intelligence)
- **Confidence Rating**: 61%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from agent-of-empires-agent-of-empires-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/agent-of-empires-agent-of-empires-learnings.md`  
> **Source**: github ([https://github.com/agent-of-empires/agent-of-empires](https://github.com/agent-of-empires/agent-of-empires))  
> **Source Version**: `4d535fb5`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-12T13:32:27.416Z  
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
> **Harvest Timestamp**: 2026-12-12T13:32:27.409Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `agent-of-empires/agent-of-empires`
- **Description**: Manage multiple Claude Code, OpenCode agents from either TUI or Web for easy access on mobile. Also supports Mistral Vibe, Codex CLI, Gemini CLI, Pi.dev, Copilot CLI, Factory Droid Coding.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 5503 stars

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
- **Issue #6845** (2026-12-11): **The "Profile override" hooks badge reads below 7:1 on five builtin themes**
  *Symptoms*: Drafted with Claude Opus 5.5 via a conversation with klubrake.  ## What happens  The hooks panel labels each lifecycle hook with where its commands come from. The "Profile override" badge uses `bg-brand-600/15 text-brand-400` (`web/src/components/profiles/HooksReadOnlyPanel.tsx:4`). #6823 moved the panel's other three badges ("Overridden: none", "Inherited from global", "None") to `text-text-secondary`, which the theme projection lifts to 7:1, but left this one on `text-brand-400`. DESIGN.md now asks for 7:1 on text people read; the badge reaches it on four of the nine builtin themes.  The badge is 11px on phones and 13px on desktop (`text-[11px] md:text-meta`), so it is normal-size text for WCAG.  ## Where it shows  - Settings, Profiles: the "Lifecycle hooks" panel under the picked Profile (`ProfilesSection.tsx:287`), for every hook the Profile overrides. - The read-only Settings, Hooks page in progress for #6421 reuses the same panel and badge.  ## Measurements  Computed from main 870efc0cb's theme projection (`src/tui/styles/resolved.rs:197-218`; light themes invert the brand ramp, so `brand-400` is the accent mixed 35% toward black there and 20% toward white on dark themes). The chip colour is `brand-600` at 15% over the panel's `surface-900`. WCAG AA for normal text is 4.5:1; DESIGN.md's reading-text floor is 7:1.  | Theme | Appearance | brand-400 | Chip | Ratio | AA 4.5 | 7:1 | | --- | --- | --- | --- | --- | --- | --- | | catppuccin-latte | light | #a54107 | #f1e0d9 | 

- **Issue #6794** (2026-12-10): **Clear the stale Project registry error after a successful picker retry**
  *Symptoms*: ### What happened?  Follow-up to #6753. In the TUI New Session dialog, press Ctrl+P on Path while the Project registry is unreadable. Close the picker, restore the registry, then press Ctrl+P again in the same dialog. The picker now lists Projects, but the previous “Could not load registered Projects” error can still appear after closing it.  Clear the registry error on a successful retry and preserve unrelated errors. Cover a failed read followed by a successful read in the same dialog.  [Picker code](https://github.com/agent-of-empires/agent-of-empires/blob/616e3d67f5fc1c773f6a048347ee279d55bcfc3b/src/tui/dialogs/new_session/mod.rs#L2519-L2534)  ### aoe version and OS  `main` at `616e3d67`. TUI, OS-independent code path. Confirmed by source inspection. No runtime reproduction was run.  ### AI usage  AI-assisted source review and issue drafting. 
  **Post-Mortem & Fix Analysis**:
  > <!-- coderabbit-ai-generated:v1 -->  <!-- This is an auto-generated issue plan by CodeRabbit --> <details> <summary>🔗 Related PRs</summary> <dl> <dd> <br>  agent-of-empires/agent-of-empires#6753 - feat(tui): pick a project from the new session path row [merged] </dd> </dl> </details>  --- <details> <summary>📝 Issue Planner</summary> <dl> <dd> <br>  <sub>Check the box below or use the `@coderabbitai plan` command to generate an implementation plan and prompts that you can use with your favorite coding assistant.</sub>  - [ ] <!-- {"checkboxId":"8d4f2b9c-3e1a-4f7c-a9b2-d5e8f1c4a7b9"} --> Create Plan </dd> </dl> </details>   --- <details> <summary> 🧪 Issue enrichment is currently in open beta.</summary> <dl> <dd> <br>   You can configure auto-planning by selecting labels in the issue_enrichment configuration.  To disable automatic issue enrichment, add the following to your `.coderabbit.yaml`: ```yaml issue_enrichment:   auto_enrich:     enabled: false ``` </dd> </dl> </details>  💬 Ha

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

### Incident Patch 1: `fddb33d6` (2026-12-10)
**Commit Message**: fix(web): redial dead sockets when a suspended page resumes (#6649)

* fix(web): redial dead sockets when a suspended page resumes

A suspended page can come back with its WebSocket still reporting OPEN or
CONNECTING while it is dead, so returning to the app left the live terminal
and the status stream down until a reload. A resume now redials regardless of
the reported state, once per resume across visibilitychange, pageshow and
online.

🤖 Generated with Codebuff
Co-Authored-By: Codebuff <[REDACTED_EMAIL]>

* fix(web): hold the resume grace across the events of one resume

The grace covered only a CONNECTING redial, so a replacement that opened
between the resume's pageshow and visibilitychange was closed again.

🤖 Generated with Codebuff
Co-Authored-By: Codebuff <[REDACTED_EMAIL]>

* fix(web): keep the resume grace open through the delayed redial

A stalled close redials on its 2 s deadline, after the grace set by the
resume event had expired, so the next event closed that replacement too.

🤖 Generated with Codebuff
Co-Authored-By: Codebuff <[REDACTED_EMAIL]>

* fix(web): give each hide and show its own resume redial

The comfort window of an earlier resume otherwise swallowed

**File**: `web/src/hooks/domEvents.ts` (modified, +10/-0)
```diff
@@ -1,3 +1,13 @@
+// A resume fires visibilitychange, pageshow and online together; only the first may redial.
+export const RESUME_DIAL_GRACE_MS = 2000;
+// A shorter hide leaves a socket intact, so replacing it would cost a resync and its pane claim.
+export const RESUME_HIDDEN_MIN_MS = 5000;
+
+/** Whether a page hidden at `hiddenAt` (0 while visible) stayed hidden long enough to be suspended. */
+export function hiddenLongEnough(hiddenAt: number): boolean {
+  return hiddenAt !== 0 && Date.now() - hiddenAt >= RESUME_HIDDEN_MIN_MS;
+}
+
 /** Register `handler` for every [target, type] pair and return a remover for all of them. */
 export function listen(handler: EventListener, ...events: [EventTarget, string][]): () => void {
   for (const [target, type] of events) target.addEventListener(type, handler);
```

**File**: `web/src/hooks/useLiveTerminal.test.ts` (modified, +471/-6)
```diff
@@ -1,7 +1,7 @@
 // @vitest-environment jsdom
 
 import { act, renderHook } from "@testing-library/react";
-import { beforeEach, describe, expect, it, vi } from "vitest";
+import { afterEach, beforeEach, describe, expect, it, vi } from "vitest";
 import { MAX_RETRIES, retryDelayMs } from "../lib/wsBackoff";
 import { applyPatch, frameLines, useLiveTerminal } from "./useLiveTerminal";
 
@@ -32,7 +32,10 @@ class FakeWS {
     this.sent.push(typeof data === "string" ? data : new Uint8Array(data as ArrayBuffer));
   }
   close() {
+    const connecting = this.readyState === FakeWS.CONNECTING;
     this.readyState = FakeWS.CLOSED;
+    // A browser fails a close during CONNECTING, so the handler still hears about it.
+    if (connecting) act(() => this.onclose?.(new CloseEvent("close", { code: 1006 })));
   }
   open() {
     this.readyState = FakeWS.OPEN;
@@ -51,12 +54,26 @@ class FakeWS {
   }
 }
 
+/** The claim frames `ws` sent, in order. */
+const claims = (ws: FakeWS) =>
+  ws
+    .json()
+    .filter(({ type }) => type === "claim" || type === "claim_if_vacant")
+    .map(({ type }) => type);
+
 beforeEach(() => {
   auth.token = null;
   FakeWS.sockets.length = 0;
   vi.stubGlobal("WebSocket", FakeWS);
 });
 
+afterEach(() => Reflect.deleteProperty(document, "visibilityState"));
+
+/** jsdom reports the page visible; a resume test drives its own hide and show. */
+function setVisibility(state: "visible" | "hidden") {
+  Object.defineProperty(document, "visibilityState", { configurable: true, value: state });
+}
+
 /** Render the hook and return it with its (optionally opened) socket. */
 function mount(openSocket = true) {
   const hook = renderHook(() => useLiveTerminal("s1", false, "live-ws"));
@@ -203,6 +220,21 @@ describe("socket protocols", () => {
 });
 
 describe("reconnect", () => {
+  const hide = () => {
+    setVisibility("hidden");
+    act(() => document.dispatchEvent(new Event("visibilitychange")));
+  };
+  const show = () => {
+    setVisibility("visible");
+    act(() => document.dispatchEvent(new Event("visibilitychange")));
+  };
+  /** A hide long enough that the page may have been suspended, then the return. */
+  const suspendAndReturn = () => {
+    hide();
+    act(() => vi.advanceTimersByTime(5_000));
+    show();
+  };
+
   const closeAbnormally = (ws: FakeWS) => {
     ws.readyState = FakeWS.CLOSED;
     act(() => ws.onclose?.(new CloseEvent("close", { code: 1006 })));
@@ -255,6 +287,260 @@ describe("reconnect", () => {
     }
   });
 
+  it("asks a socket a resume leaves OPEN for a frame, and keeps it when it answers", () => {
+    vi.useFakeTimers();
+    try {
+      const { result, ws } = mount();
+      ws.deliver({ type: "size_owner", is_owner: true });
+      suspendAndReturn();
+      // The probe is a resync: a live socket answers, so it keeps the pane and the resync costs no redial.
+      expect(ws.json()).toContainEqual(expect.objectContaining({ type: "resync" }));
+      ws.deliver(frame(2, "a\nb\nc\n"));
+
+      act(() => vi.advanceTimersByTime(5_000));
+      expect(FakeWS.sockets).toHaveLength(1);
+      expect(ws.readyState).toBe(FakeWS.OPEN);
+      expect(result.current.state).toMatchObject({ connected: true, isOwner: true });
+    } finally {
+      vi.clearAllTimers();
+      vi.useRealTimers();
+    }
+  });
+
+  it("holds the resume grace for a probed socket, so a pageshow sends no second probe", () => {
+    vi.useFakeTimers();
+    try {
+      const { ws } = mount();
+      suspendAndReturn();
+      // The socket answered the probe, so its transport, grid and claim stand.
+      ws.deliver(frame(2, "a\nb\nc\n"));
+      expect(ws.json().filter(({ type }) => type === "resync")).toHaveLength(1);
+
+      act(() => vi.advanceTimersByTime(1_000));
+      act(() => window.dispatchEvent(new Event("pageshow")));
+      expect(ws.json().filter(({ type }) => type === "resync")).toHaveLength(1);
+    } finally {
+      vi.clearAllTimers();
+      vi.useRealTimers();
+    }
+  });
+
+  it("redials a resumed socket that stays silent, and its replacement waits for a vacant claim", () => {
+    vi.useFakeTimers();
+    try {
+      const { result, ws } = mount();
+      ws.deliver({ type: "size_owner", is_owner: true });
+      suspendAndReturn();
+      // Nothing answered the probe, so the browser's OPEN was stale.
+      expect(FakeWS.sockets).toHaveLength(1);
+      act(() => vi.advanceTimersByTime(3_001));
+      expect(ws.readyState).toBe(FakeWS.CLOSED);
+
+      // The redial waits for this socket's close so the server releases its size claim first.
+      expect(FakeWS.sockets).toHaveLength(1);
+      act(() => ws.onclose?.(new CloseEvent("close")));
+      expect(FakeWS.sockets).toHaveLength(2);
+      FakeWS.sockets[1]!.open();
+      // The dead socket never said the pane was free, so the replacement may only take it if vacant.
+      expect(FakeWS.sockets[1]!.json()).toContainEqual(expect.objectContaining({ type: "claim_if_vacant" }));
+      expect(Fa
```

**File**: `web/src/hooks/useLiveTerminal.ts` (modified, +150/-41)
```diff
@@ -1,6 +1,6 @@
 import { useCallback, useEffect, useEffectEvent, useLayoutEffect, useRef } from "react";
 import { useSnapshotStore } from "./useSnapshotStore";
-import { listen } from "./domEvents";
+import { hiddenLongEnough, listen, RESUME_DIAL_GRACE_MS } from "./domEvents";
 import { getOrCreateDeviceBindingSecret } from "../lib/deviceBinding";
 import { getToken } from "../lib/token";
 import { buttonMouseBytes, wheelMouseBytes } from "../lib/liveMouse";
@@ -18,6 +18,8 @@ const CLOSE_CODE_PTY_DEAD = 4001;
 const MAX_PENDING_INPUT_BYTES = 64 * 1024;
 // A close handshake can stall for a minute on a dead network, so a redial stops waiting for it.
 const REDIAL_CLOSE_TIMEOUT_MS = 2000;
+// A resumed socket silent for this long is dead, whatever its readyState claims.
+const RESUME_PROBE_MS = 3000;
 
 export interface LiveStats {
   frames: number;
@@ -91,7 +93,7 @@ export function useLiveTerminal(
   const retryCountRef = useRef(0);
   // The live socket a user redial closed; its onclose reconnects instead of backing off.
   const redialRef = useRef<WebSocket | null>(null);
-  // The next socket takes control outright instead of waiting for a vacant lock.
+  // A tap arms the next socket to open to take control outright; only spent retries drop it.
   const claimOnOpenRef = useRef(false);
   const connectRef = useRef<(() => void) | null>(null);
   const desiredRef = useRef<{
@@ -128,6 +130,31 @@ export function useLiveTerminal(
     [sendIfOpen],
   );
 
+  /** Waits for `ws` to close so the server releases its size claim, then redials; a stalled close still
+   *  redials on the deadline. The next socket's claim is whatever a tap armed. */
+  const closeAndRedial = useCallback(
+    (ws: WebSocket, reconnecting: boolean) => {
+      redialRef.current = ws;
+      setState((prev) => ({ ...prev, retryCount: 0 }));
+      retryTimerRef.current = setTimeout(() => {
+        if (redialRef.current !== ws) return;
+        redialRef.current = null;
+        setState((prev) => ({
+          ...prev,
+          connected: false,
+          isOwner: false,
+          ownerKnown: false,
+          ownerKind: null,
+          retryCount: 0,
+          ...(reconnecting ? { reconnecting: true } : {}),
+        }));
+        connectRef.current?.();
+      }, REDIAL_CLOSE_TIMEOUT_MS);
+      ws.close();
+    },
+    [setState],
+  );
+
   const setWindowInternal = useCallback(
     (lines: number) => {
       if (desiredRef.current.window === lines) return;
@@ -153,6 +180,42 @@ export function useLiveTerminal(
     setState(() => INITIAL_STATE);
 
     let disposed = false;
+    let resumeWindowEnd = 0;
+    // Bumped on every hide, so a hide voids the redial an earlier resume asked for.
+    let resumeEpoch = 0;
+    // Epoch of the resume redial still waiting for its socket's close, -1 when none is pending.
+    let resumeRedial = -1;
+    // When the page was hidden, 0 while it is visible.
+    let hiddenAt = 0;
+    let dialedAt = 0;
+    // The socket a resume is waiting on: a frame proves it alive, silence replaces it.
+    let probedSocket: WebSocket | null = null;
+    let probeTimer: ReturnType<typeof setTimeout> | null = null;
+    const stopProbe = () => {
+      if (probeTimer) clearTimeout(probeTimer);
+      probeTimer = null;
+      probedSocket = null;
+    };
+    const probeAlive = (ws: WebSocket) => {
+      if (probedSocket === ws) return;
+      stopProbe();
+      probedSocket = ws;
+      probeTimer = setTimeout(() => {
+        probeTimer = null;
+        probedSocket = null;
+        if (disposed || wsRef.current !== ws) return;
+        // A redial already waited for this socket's close and settled its claim; the verdict is moot.
+        if (redialRef.current === ws) return;
+        if (retryTimerRef.current) clearTimeout(retryTimerRef.current);
+        retryCountRef.current = 0;
+        resumeRedial = resumeEpoch;
+        // The socket never confirmed the ownership it last reported, so its replacement may not take
+        // the pane from a viewer that holds it now.
+        closeAndRedial(ws, true);
+      }, RESUME_PROBE_MS);
+      // A resync republishes even when the frame is unchanged, so any frame proves the socket alive.
+      ws.send(encodeControl({ type: "resync" }));
+    };
     const stats: LiveStats = { frames: 0, patches: 0, wireBytes: 0, resyncs: 0 };
     let inflater: FrameInflater | null = null;
     const disposeInflater = () => {
@@ -162,6 +225,10 @@ export function useLiveTerminal(
 
     function connect() {
       if (disposed) return;
+      dialedAt = Date.now();
+      // A dial that answers this resume keeps its grace open for the resume's later events.
+      if (resumeRedial === resumeEpoch) resumeWindowEnd = Date.now() + RESUME_DIAL_GRACE_MS;
+      resumeRedial = -1;
       disposeInflater();
       ownerKnownRef.current = false;
       // A replaced socket's onclose returns early, so its ownership must not outlive it here.
@@ -318,6 +385,7 @@ export fun
```

**File**: `web/src/hooks/useSessionStatusStream.test.ts` (modified, +93/-0)
```diff
@@ -33,6 +33,7 @@ describe("useSessionStatusStream", () => {
 
   afterEach(() => {
     setServerDown(false);
+    Reflect.deleteProperty(document, "visibilityState");
     vi.useRealTimers();
     vi.unstubAllGlobals();
   });
@@ -151,6 +152,98 @@ describe("useSessionStatusStream", () => {
     expect(result.current.delayed).toBe(false);
   });
 
+  it("keeps a stream the browser never closed through a short hide", () => {
+    mount();
+    const ws = FakeSocket.all[0]!;
+    act(() => ws.onopen?.());
+
+    Object.defineProperty(document, "visibilityState", { configurable: true, value: "hidden" });
+    act(() => document.dispatchEvent(new Event("visibilitychange")));
+    act(() => void vi.advanceTimersByTime(1_000));
+    Object.defineProperty(document, "visibilityState", { configurable: true, value: "visible" });
+    act(() => document.dispatchEvent(new Event("visibilitychange")));
+
+    expect(ws.close).not.toHaveBeenCalled();
+    expect(FakeSocket.all).toHaveLength(1);
+  });
+
+  it("redials a stream the browser never closed once the page is resumed, and only once per resume", () => {
+    const { handlers } = mount();
+    const ws = FakeSocket.all[0]!;
+    act(() => ws.onopen?.());
+
+    Object.defineProperty(document, "visibilityState", { configurable: true, value: "hidden" });
+    act(() => document.dispatchEvent(new Event("visibilitychange")));
+    act(() => void vi.advanceTimersByTime(5_000));
+    Object.defineProperty(document, "visibilityState", { configurable: true, value: "visible" });
+    act(() => document.dispatchEvent(new Event("visibilitychange")));
+    expect(ws.close).toHaveBeenCalled();
+    expect(FakeSocket.all).toHaveLength(2);
+
+    // The pageshow that accompanies the same resume must not close the fresh socket.
+    act(() => window.dispatchEvent(new Event("pageshow")));
+    expect(FakeSocket.all).toHaveLength(2);
+    expect(FakeSocket.all[1]!.close).not.toHaveBeenCalled();
+    expect(handlers.onResync).not.toHaveBeenCalled();
+  });
+
+  it("redials a suspend-length hide's stream on a pageshow or an online alone", () => {
+    for (const event of ["pageshow", "online"]) {
+      FakeSocket.all = [];
+      const { unmount } = mount();
+      const ws = FakeSocket.all[0]!;
+      act(() => ws.onopen?.());
+
+      Object.defineProperty(document, "visibilityState", { configurable: true, value: "hidden" });
+      act(() => document.dispatchEvent(new Event("visibilitychange")));
+      act(() => void vi.advanceTimersByTime(5_000));
+      // The page is back, but only the network event announces it.
+      Object.defineProperty(document, "visibilityState", { configurable: true, value: "visible" });
+      act(() => window.dispatchEvent(new Event(event)));
+
+      expect(ws.close).toHaveBeenCalled();
+      expect(FakeSocket.all, event).toHaveLength(2);
+      unmount();
+    }
+  });
+
+  it("does not answer a later network event with the resume a fresh dial absorbed", () => {
+    const { handlers } = mount();
+    const ws = FakeSocket.all[0]!;
+    act(() => ws.onopen?.());
+
+    Object.defineProperty(document, "visibilityState", { configurable: true, value: "hidden" });
+    act(() => document.dispatchEvent(new Event("visibilitychange")));
+    act(() => void vi.advanceTimersByTime(5_000));
+    // The stream drops while hidden and its backoff dial comes up inside the resume's grace.
+    act(() => ws.onclose?.());
+    act(() => void vi.advanceTimersByTime(200));
+    expect(FakeSocket.all).toHaveLength(2);
+    Object.defineProperty(document, "visibilityState", { configurable: true, value: "visible" });
+    act(() => document.dispatchEvent(new Event("visibilitychange")));
+    expect(FakeSocket.all).toHaveLength(2);
+
+    // An hour later a Wi-Fi flap must not inherit that absorbed resume.
+    act(() => void vi.advanceTimersByTime(3_600_000));
+    act(() => window.dispatchEvent(new Event("online")));
+    expect(FakeSocket.all).toHaveLength(2);
+    expect(handlers.onResync).not.toHaveBeenCalled();
+  });
+
+  it("leaves a live stream alone when the network returns without a suspend", () => {
+    const { handlers } = mount();
+    const ws = FakeSocket.all[0]!;
+    act(() => ws.onopen?.());
+
+    // A Wi-Fi flap on a page that never hid says nothing about the stream, and a redial refetches the list.
+    act(() => window.dispatchEvent(new Event("online")));
+    act(() => window.dispatchEvent(new Event("pageshow")));
+
+    expect(ws.close).not.toHaveBeenCalled();
+    expect(FakeSocket.all).toHaveLength(1);
+    expect(handlers.onResync).not.toHaveBeenCalled();
+  });
+
   it("redials at once when the Daemon answers again instead of waiting out the backoff", () => {
     const loaded = Date.now();
     const { result } = mount();
```

**File**: `web/src/hooks/useSessionStatusStream.ts` (modified, +31/-0)
```diff
@@ -5,6 +5,7 @@ import type { StatusSoundEvent } from "../lib/statusSounds";
 import { useServerDown } from "../lib/connectionState";
 import { retryDelayMs } from "../lib/wsBackoff";
 import { acpSocketProtocols } from "./acpSession/useAcpConnection";
+import { hiddenLongEnough, listen, RESUME_DIAL_GRACE_MS } from "./domEvents";
 import { useLatestRef } from "./useLatestRef";
 import { useSnapshotStore } from "./useSnapshotStore";
 
@@ -48,9 +49,11 @@ export function useSessionStatusStream(handlers: SessionStatusStreamHandlers): S
     let timer: ReturnType<typeof setTimeout> | undefined;
     let attempt = 0;
     let stopped = false;
+    let dialedAt = 0;
 
     const connect = () => {
       timer = undefined;
+      dialedAt = Date.now();
       const protocol = window.location.protocol === "https:" ? "wss" : "ws";
       const socket = new WebSocket(
         `${protocol}://${window.location.host}/api/sessions/status/ws`,
@@ -119,9 +122,37 @@ export function useSessionStatusStream(handlers: SessionStatusStreamHandlers): S
       if (timer !== undefined) redial();
     };
 
+    let hiddenAt = 0;
+    // A socket the browser still reports open can be dead after a suspend, so a suspend-length resume
+    // redials it. The events of one wake arrive together, so the redial they cause is the only one.
+    const resume = () => {
+      if (document.visibilityState !== "visible") return;
+      if (hiddenAt === 0) return;
+      const suspended = hiddenLongEnough(hiddenAt);
+      // Consume the hide even when the grace absorbs this resume, so a later network event cannot answer it.
+      hiddenAt = 0;
+      if (!suspended) return;
+      if (Date.now() - dialedAt < RESUME_DIAL_GRACE_MS) return;
+      redial();
+    };
+    const onVisibility = () => {
+      if (document.visibilityState === "hidden") {
+        hiddenAt = Date.now();
+        return;
+      }
+      if (document.visibilityState !== "visible") return;
+      resume();
+    };
+    const stopVisibility = listen(onVisibility, [document, "visibilitychange"]);
+    // A page back from the bfcache can show a pageshow or an online without a visibilitychange, so both
+    // reach the same resume decision.
+    const stopNetwork = listen(resume, [window, "pageshow"], [window, "online"]);
+
     connect();
     return () => {
       stopped = true;
+      stopVisibility();
+      stopNetwork();
       clearTimeout(timer);
       ws?.close();
     };
```

**File**: `web/tests/coverage-matrix.json` (modified, +2/-2)
```diff
@@ -770,7 +770,7 @@
         "web/src/hooks/useCommandActions.ts",
         "web/src/lib/liveControl.ts"
       ],
-      "notes": "A view-only tab docks one strip above where you type (above the key bar on phones): \"Open in the TUI.\", \"Open in another Web dashboard window.\" or, without the Daemon's owner kind (#5543), \"Open in another window.\", then \"Take control to type.\"; Take control and the command palette's Take control send claim. × collapses it to a View only button, remembered per Session, surface and pane. A blocked key holds \"Not sent. Take control to type.\" for 2 s, restarted per key, and only then does a plain Tab from the terminal's input or App's keyboard proxy reach Take control; otherwise Tab stays terminal input. Take control from that escape gives focus back to the input or proxy it came from (a fine-pointer click falls back to the terminal's input; a touch tap moves nothing), and the claim follows the grid without the strip even when a fit was already queued at the click. A read-only Daemon shows a steady strip; disconnects keep the connection banner. The live ping-pong cases take control through the strip; at 375px the owner's taller grid crops from the top so its input line stays visible."
+      "notes": "A view-only tab docks one strip above where you type (above the key bar on phones): \"Open in the TUI.\", \"Open in another Web dashboard window.\" or, without the Daemon's owner kind (#5543), \"Open in another window.\", then \"Take control to type.\"; Take control and the command palette's Take control send claim. × collapses it to a View only button, remembered per Session, surface and pane. A blocked key holds \"Not sent. Take control to type.\" for 2 s, restarted per key, and only then does a plain Tab from the terminal's input or App's keyboard proxy reach Take control; otherwise Tab stays terminal input. Take control from that escape gives focus back to the input or proxy it came from (a fine-pointer click falls back to the terminal's input; a touch tap moves nothing), and the claim follows the grid without the strip even when a fit was already queued at the click. A read-only Daemon shows a steady strip; disconnects keep the connection banner. A return from a hide of 5 s or more, long enough for the page to have been suspended, asks a socket the browser still reports OPEN for a frame and keeps it when it answers, so only a silent one is replaced; the replacement waits for a vacant claim instead of taking the pane the dead socket last reported, and its redial waits for the old socket's close so the size claim is released first. A Take control claim stays armed across a redial still waiting for its socket's close and across a replacement dial that fails before opening and across a plain Reconnect press, and a Session change drops it. A dial left CONNECTING is replaced without waiting, and a shorter tab switch leaves an OPEN socket alone. A network event that never hid the page probes the OPEN socket and keeps it when it answers. The live ping-pong cases take control through the strip; at 375px the owner's taller grid crops from the top so its input line stays visible."
     },
     {
       "id": "terminal.mobile-live-wheel-forward",
@@ -4070,7 +4070,7 @@
         "web/src/components/TopBar.tsx",
         "web/src/App.tsx"
       ],
-      "notes": "#6426: with the status stream closed for 10 s while the sessions poll answers, the header says Live updates are delayed with Reconnect and Dismiss (a dot opening them on a phone). Reconnect redials at once with the backoff reset and refetches the list; Dismiss holds until the stream's next drop. An unreachable Daemon stays the red banner's, and its return redials the stream at once. The phone popover owns its Escape and returns focus to the dot; a notice removed with focus inside hands focus to the next header control."
+      "notes": "#6426: with the status stream closed for 10 s while the sessions poll answers, the header says Live updates are delayed with Reconnect and Dismiss (a dot opening them on a phone). Reconnect redials at once with the backoff reset and refetches the list; Dismiss holds until the stream's next drop. An unreachable Daemon stays the red banner's, and its return redials the stream at once. A page resume after a hide of 5 s or more redials a stream the browser never closed, once per resume even when visibilitychange, pageshow and online arrive together, and a resume that only a pageshow or an online announces after such a hide still redials once, while a shorter tab switch leaves it alone and an online or pageshow on a page that never hid does not redial the stream or refetch the list. The phone popover owns its Escape and returns focus to the dot; a notice removed with focus inside hands focus to the next header control."
     },
     {
       "id": "connectivity.live-updates-delayed-browser",
```

---

### Incident Patch 2: `4d535fb5` (2026-12-11)
**Commit Message**: feat(tui): draw New Session's pickers inside its own frame (#6747)

* feat(tui): draw New Session's pickers inside its own frame

Recent projects, Browse, the group, branch and registered-project pickers
each drew a second centred box over New Session. While one is open it now
takes the form's place inside New Session's frame, titled
"New Session › <picker>" (or "Worktree Configuration › ..."), at the
form's width and top edge, grown down to the picker's usual rows. Esc
steps back from Browse to Recent projects to the form in that one box, and
Browse's help replaces its entries instead of opening a third box.

ListPicker gains render_in(rect), the body without a border; its render()
is that body in its own centred box, as before, for the rename and
project-session pickers. DirPicker, used only here, draws only in place.

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

* fix(tui): size Browse help to its own lines and pin the cut Browse title

The ? help replaces the entries in Browse but the box was sized for the
entries alone, so with an empty folder or a filter with no match only
six of its ten lines fit and Ctrl+H, Esc and the closing hint were cut
off. The box now takes the

**File**: `src/tui/components/dir_picker.rs` (modified, +62/-70)
```diff
@@ -10,6 +10,7 @@ use tui_input::Input;
 
 use super::hint_buttons::{Hint, HintButtons};
 use super::scroll::calculate_scroll;
+use super::text::{rendered_width, suffix_within_width};
 use super::text_input::set_prefixed_input_cursor_position;
 use crate::tui::dialogs::{contains, hover_select, row_index};
 use crate::tui::styles::Theme;
@@ -311,51 +312,52 @@ impl DirPicker {
         }
     }
 
-    /// Truncate a path display string from the left to fit within max_len characters,
-    /// prefixing with "..." when truncated.
-    fn truncate_path(path: &str, max_len: usize) -> String {
-        let char_count = path.chars().count();
-        if char_count <= max_len {
+    /// Cut a path from the left to fit `max_width` display cells, prefixing "..." when cut.
+    fn truncate_path(path: &str, max_width: usize) -> String {
+        if rendered_width(path) <= max_width {
             return path.to_string();
         }
-        let ellipsis = "...";
-        let ellipsis_len = ellipsis.len(); // 3, all ASCII
-        let available = max_len.saturating_sub(ellipsis_len);
-        if available == 0 {
-            return ellipsis.chars().take(max_len).collect();
+        if max_width <= 3 {
+            return ".".repeat(max_width);
         }
-        // Take `available` characters from the right end of the path
-        let skip = char_count - available;
-        let tail: String = path.chars().skip(skip).collect();
-        format!("{}{}", ellipsis, tail)
+        format!("...{}", suffix_within_width(path, max_width - 3))
     }
 
-    pub fn render(&mut self, frame: &mut Frame, area: Rect, theme: &Theme) {
+    /// "Browse: <path>", the path cut from the left to fit `max_len` cells in all.
+    pub fn browse_title(&self, max_len: usize) -> String {
+        let path_budget = max_len.saturating_sub("Browse: ".len());
+        format!(
+            "Browse: {}",
+            Self::truncate_path(&self.cwd.to_string_lossy(), path_budget)
+        )
+    }
+
+    /// Rows a frame needs inside its border: up to 10 entries with the filter, spacer, hint and margins, or,
+    /// while `?` is open, every help line with its margins, whatever the entries.
+    pub fn body_height(&self) -> u16 {
+        if self.show_help {
+            return self.help_bindings().len() as u16 + 5;
+        }
+        self.filtered_dirs().len().min(10) as u16 + 5
+    }
+
+    /// The filter, entries and hints inside `area`, with no border: the parent frames it and titles it
+    /// with [`Self::browse_title`]. The `?` help replaces them in the same place.
+    pub fn render_in(&mut self, frame: &mut Frame, area: Rect, theme: &Theme) {
+        self.dialog_area = area;
+        if self.show_help {
+            self.rows_area = Rect::default();
+            self.more_above_area = Rect::default();
+            self.more_below_area = Rect::default();
+            let help = Layout::default()
+                .margin(1)
+                .constraints([Constraint::Min(1)])
+                .split(area)[0];
+            frame.render_widget(Paragraph::new(self.help_lines(theme)), help);
+            return;
+        }
         let filtered = self.filtered_dirs();
-        let max_visible: usize = 10;
-        let list_height = filtered.len().min(max_visible) as u16;
-        // filter input (1) + spacer (1) + list + hint (1) + borders (2) + margin (2)
-        let dialog_height = (list_height + 7).min(area.height);
-        let dialog_width: u16 = 60.min(area.width.saturating_sub(4));
-
-        let dialog_area = crate::tui::dialogs::centered_rect(area, dialog_width, dialog_height);
-        self.dialog_area = dialog_area;
-        frame.render_widget(Clear, dialog_area);
-
-        // " Browse: <path> " with border chars leaves dialog_width - 2 for content,
-        // and the "Browse: " prefix + spaces take 10 chars.
-        let max_path_len = (dialog_width as usize).saturating_sub(12);
-        let path_display = Self::truncate_path(&self.cwd.to_string_lossy(), max_path_len);
-        let title = format!(" Browse: {} ", path_display);
-        let block = Block::default()
-            .borders(Borders::ALL)
-            .border_type(BorderType::Rounded)
-            .border_style(Style::default().fg(theme.accent))
-            .title(title)
-            .title_style(Style::default().fg(theme.title).bold());
-
-        let inner = block.inner(dialog_area);
-        frame.render_widget(block, dialog_area);
+        let inner = area;
 
         let chunks = Layout::default()
             .direction(Direction::Vertical)
@@ -466,30 +468,10 @@ impl DirPicker {
 
         self.footer
             .render(frame, chunks[3], theme, &HINTS, Alignment::Left);
-
-        if self.show_help {
-            self.render_help_overlay(frame, area, theme);
-        }
     }
 
-    fn render_help_overlay(&self, frame: &mut Frame, area: Rect, theme: &Theme) {
-        let dialog_width: u16 = 50;
-        let dialog_height: u16 = 16;
-
-        let dialog_area 
```

**File**: `src/tui/components/list_picker.rs` (modified, +34/-22)
```diff
@@ -8,7 +8,7 @@ use tui_input::Input;
 
 use unicode_width::UnicodeWidthChar;
 
-use super::hint_buttons::HintButtons;
+use super::hint_buttons::{Hint, HintButtons};
 use super::text_input::set_prefixed_input_cursor_position;
 use crate::tui::styles::Theme;
 
@@ -237,24 +237,33 @@ impl ListPicker {
         }
     }
 
-    pub fn render(&mut self, frame: &mut Frame, area: Rect, theme: &Theme) {
-        // Compute the dialog rect first (only needs the filtered count)
-        // and stash it before calling `filtered_items()` again below.
-        // The cached `filtered_items()` borrow holds self immutably for
-        // its whole lifetime, which conflicts with the `&mut self`
-        // assignment to `dialog_area` if we keep one Vec around.
-        let max_visible: usize = 8;
-        let filtered_count = self.filtered_items().len();
-        let list_height = filtered_count.min(max_visible) as u16;
-        // filter input (1) + border gap (1) + list + hint (1) + borders (2) + margin (2)
-        let dialog_height = (list_height + 7).min(area.height);
+    /// The picker's title, for a parent that frames [`Self::render_in`] itself.
+    pub fn title(&self) -> &str {
+        &self.title
+    }
+
+    /// The footer hints, which also set the narrowest width that fits them.
+    fn hints(&self) -> Vec<Hint<'static>> {
         let mut hints = vec![
             ("Type", "filter", KeyCode::Null),
             ("Enter", "select", KeyCode::Null),
         ];
         hints.extend(self.action);
         hints.push(("Esc", "cancel", KeyCode::Esc));
+        hints
+    }
+
+    /// Rows a frame needs around the body to show up to 8 items: filter, spacer, list, hint, margins.
+    pub fn body_height(&self) -> u16 {
+        self.filtered_items().len().min(8) as u16 + 5
+    }
+
+    /// A centred box of its own, titled, over `area`.
+    pub fn render(&mut self, frame: &mut Frame, area: Rect, theme: &Theme) {
+        // borders (2) around the body
+        let dialog_height = (self.body_height() + 2).min(area.height);
         // Wide enough for every hint: borders and margins take 4 columns.
+        let hints = self.hints();
         let hints_width: usize = hints
             .iter()
             .map(|(key, label, _)| key.chars().count() + 1 + label.chars().count())
@@ -263,23 +272,26 @@ impl ListPicker {
         let dialog_width = 50.max(hints_width as u16 + 4);
 
         let dialog_area = crate::tui::dialogs::centered_rect(area, dialog_width, dialog_height);
-        self.dialog_area = dialog_area;
-        // Own the filtered list (Vec<String>) instead of borrowing
-        // (Vec<&String>) so subsequent `&mut self` writes below don't
-        // conflict with the borrow.
-        let filtered: Vec<String> = self.filtered_items().into_iter().cloned().collect();
         frame.render_widget(Clear, dialog_area);
-
-        let title = format!(" {} ", self.title);
         let block = Block::default()
             .borders(Borders::ALL)
             .border_type(BorderType::Rounded)
             .border_style(Style::default().fg(theme.accent))
-            .title(title)
+            .title(format!(" {} ", self.title))
             .title_style(Style::default().fg(theme.title).bold());
-
         let inner = block.inner(dialog_area);
         frame.render_widget(block, dialog_area);
+        self.render_in(frame, inner, theme);
+        // A click on the border keeps the picker open; one outside it cancels.
+        self.dialog_area = dialog_area;
+    }
+
+    /// The filter, list and hints inside `area`, with no border: the parent frames and titles it.
+    pub fn render_in(&mut self, frame: &mut Frame, area: Rect, theme: &Theme) {
+        self.dialog_area = area;
+        let hints = self.hints();
+        // Owned, so the `&mut self` writes below don't conflict with the borrow.
+        let filtered: Vec<String> = self.filtered_items().into_iter().cloned().collect();
 
         let chunks = Layout::default()
             .direction(Direction::Vertical)
@@ -290,7 +302,7 @@ impl ListPicker {
                 Constraint::Min(1),    // list
                 Constraint::Length(1), // hint
             ])
-            .split(inner);
+            .split(area);
 
         // Filter input
         let filter_value = self.filter.value();
```

**File**: `src/tui/components/text.rs` (modified, +19/-0)
```diff
@@ -150,6 +150,25 @@ pub fn prefix_within_width(text: &str, max_width: usize) -> &str {
     &text[..end]
 }
 
+/// The longest suffix of `text` that fits in `max_width` display cells, cut at a cluster boundary
+/// and measured like [`prefix_within_width`].
+pub fn suffix_within_width(text: &str, max_width: usize) -> &str {
+    use ratatui::buffer::CellWidth;
+    use unicode_segmentation::UnicodeSegmentation;
+    let mut cells = 0usize;
+    let mut start = text.len();
+    for (at, g) in text.grapheme_indices(true).rev() {
+        if !g.contains(char::is_control) {
+            cells += g.cell_width() as usize;
+            if cells > max_width {
+                break;
+            }
+        }
+        start = at;
+    }
+    &text[start..]
+}
+
 /// `text` fitted to a `max_width` column of a multi-span
 /// [`ratatui::text::Line`].
 ///
```

**File**: `src/tui/dialogs/new_session/render.rs` (modified, +99/-29)
```diff
@@ -8,8 +8,9 @@ use unicode_width::UnicodeWidthChar;
 use super::{NewSessionDialog, FIELD_HELP, HELP_DIALOG_WIDTH, WT_WORKSPACE_FIELD};
 use crate::tui::components::{
     focused_input_spans, input_scroll, profile_cycler_spans, render_text_field,
-    render_text_field_with_ghost, render_tool_config_overlay, set_prefixed_input_cursor_position,
-    tool_cycler_spans, tool_row_suffix_spans, visible_slice,
+    render_text_field_with_ghost, render_tool_config_overlay, rendered_width,
+    set_prefixed_input_cursor_position, tool_cycler_spans, tool_row_suffix_spans,
+    truncate_to_width, visible_slice, ListPicker,
 };
 use crate::tui::styles::Theme;
 
@@ -248,6 +249,16 @@ impl NewSessionDialog {
             .sum();
         let dialog_height = fields_height + 4; // +2 border, +2 margin
 
+        if self.render_open_picker(
+            frame,
+            area,
+            dialog_width,
+            dialog_height,
+            "New Session",
+            theme,
+        ) {
+            return;
+        }
         let block = crate::tui::dialogs::dialog_block(" New Session ", theme);
         let (_, inner) = crate::tui::dialogs::render_dialog_frame(
             frame,
@@ -658,26 +669,87 @@ impl NewSessionDialog {
         if self.prompt_editor {
             self.render_prompt_editor(frame, full_area, theme);
         }
+    }
 
-        if self.group_picker.is_active() {
-            self.group_picker.render(frame, full_area, theme);
-        }
-
-        if self.branch_picker.is_active() {
-            self.branch_picker.render(frame, full_area, theme);
+    /// While a picker is open it takes the form's place inside the dialog's own frame, titled
+    /// "<dialog> › <picker>" (just "<picker>" when the frame is too narrow for both): the form's
+    /// width and top edge, grown down to fit the picker's rows.
+    /// Returns whether one was drawn.
+    fn render_open_picker(
+        &mut self,
+        frame: &mut Frame,
+        area: Rect,
+        width: u16,
+        form_height: u16,
+        dialog: &str,
+        theme: &Theme,
+    ) -> bool {
+        let form = crate::tui::dialogs::centered_rect(area, width, form_height);
+        // The frame takes the form's width, which a narrow terminal cuts below `width`; the border
+        // and the title's padding take 4 columns.
+        let room = (form.width as usize).saturating_sub(4);
+        let own = if self.dir_picker.is_active() {
+            "Browse: ...".len()
+        } else if let Some(picker) = self.open_list_picker() {
+            rendered_width(picker.title())
+        } else {
+            return false;
+        };
+        let mut prefix = format!("{dialog} \u{203a} ");
+        if rendered_width(&prefix) + own > room {
+            prefix.clear();
         }
-
-        if self.projects_picker.is_active() {
-            self.projects_picker.render(frame, full_area, theme);
+        let title_room = room.saturating_sub(rendered_width(&prefix));
+        let (title, body_height) = if self.dir_picker.is_active() {
+            (
+                self.dir_picker.browse_title(title_room),
+                self.dir_picker.body_height(),
+            )
+        } else if let Some(picker) = self.open_list_picker() {
+            (
+                truncate_to_width(picker.title(), title_room),
+                picker.body_height(),
+            )
+        } else {
+            return false;
+        };
+        let height = form_height.max(body_height + 2).min(area.height);
+        // Down from the form's top edge, moved up only as far as the screen's bottom needs.
+        let y = form.y.min(area.bottom().saturating_sub(height));
+        let rect = Rect::new(form.x, y, form.width, height);
+        frame.render_widget(Clear, rect);
+        let block = crate::tui::dialogs::dialog_block(format!(" {prefix}{title} "), theme);
+        let inner = block.inner(rect);
+        frame.render_widget(block, rect);
+        if self.dir_picker.is_active() {
+            self.dir_picker.render_in(frame, inner, theme);
+        } else if let Some(picker) = self.open_list_picker_mut() {
+            picker.render_in(frame, inner, theme);
         }
+        true
+    }
 
-        if self.recent_picker.is_active() {
-            self.recent_picker.render(frame, full_area, theme);
-        }
+    /// The list picker on top when several are open, in the order they used to stack.
+    fn open_list_picker(&self) -> Option<&ListPicker> {
+        [
+            &self.recent_picker,
+            &self.projects_picker,
+            &self.branch_picker,
+            &self.group_picker,
+        ]
+        .into_iter()
+        .find(|picker| picker.is_active())
+    }
 
-        if self.dir_picker.is_active() {
-            self.dir_picker.render(frame, full_area, theme);
-        }
+    fn open_list_picker_mut(&mut self) -> Option<&mut ListPicker> {
+        [
+            &mut self.recent_picker,
+            &mut self.projects_picker,
+            &mu
```

**File**: `src/tui/dialogs/new_session/tests.rs` (modified, +265/-0)
```diff
@@ -3693,3 +3693,268 @@ fn ctrl_p_clears_only_the_registry_error_once_it_reads_again() {
     dialog.handle_key(ctrl_key(KeyCode::Char('p')));
     assert_eq!(dialog.error_message, Some(unrelated));
 }
+
+/// Where the dialog's frame sits: its top and bottom rows, by its rounded corners, and how many
+/// boxes are drawn at all.
+fn frame_rows(buf: &ratatui::buffer::Buffer) -> (usize, usize, usize) {
+    let text = crate::tui::dialogs::test_render::text(buf);
+    let rows: Vec<&str> = text.lines().collect();
+    let tops: Vec<usize> = (0..rows.len()).filter(|&y| rows[y].contains('╭')).collect();
+    let bottoms: Vec<usize> = (0..rows.len()).filter(|&y| rows[y].contains('╰')).collect();
+    let boxes = text.matches('╭').count();
+    (
+        tops.first().copied().unwrap_or(usize::MAX),
+        bottoms.last().copied().unwrap_or(usize::MAX),
+        boxes,
+    )
+}
+
+#[test]
+fn each_picker_draws_inside_the_dialogs_own_frame() {
+    let tree = tempfile::tempdir().expect("tree");
+    // Longer than either frame leaves for the path on any host, so both Browse titles show it cut from the left.
+    let leaf = "a-folder-name-long-enough-to-be-cut-from-the-left";
+    let browsed = tree.path().join(leaf);
+    for name in ["alpha", "beta", "gamma"] {
+        fs::create_dir_all(browsed.join(name)).expect("subdir");
+    }
+    let root = browsed.display().to_string();
+    let cut = (
+        "Browse: ...".to_string(),
+        leaf[leaf.len() - 20..].to_string(),
+    );
+    let whole = |title: &str| (title.to_string(), title.to_string());
+    let many: Vec<String> = (1..=9).map(|n| format!("/projects/p{n}")).collect();
+    // (case, worktree view, how the title after "›" starts and ends, open)
+    type Open = Box<dyn Fn(&mut NewSessionDialog)>;
+    let cases: Vec<(&str, bool, (String, String), Open)> = vec![
+        ("recent", false, whole("Recent projects"), {
+            let many = many.clone();
+            Box::new(move |d| d.recent_picker.activate(many.clone()))
+        }),
+        ("browse", false, cut.clone(), {
+            let root = root.clone();
+            Box::new(move |d| d.dir_picker.activate(&root))
+        }),
+        (
+            "group",
+            false,
+            whole("Select Group"),
+            Box::new(|d| d.group_picker.activate(vec!["work".into(), "home".into()])),
+        ),
+        (
+            "branch",
+            true,
+            whole("Select Branch"),
+            Box::new(|d| d.branch_picker.activate(vec!["main".into(), "dev".into()])),
+        ),
+        (
+            "projects",
+            true,
+            whole("Add registered project"),
+            Box::new(|d| d.projects_picker.activate(vec!["aoe".into()])),
+        ),
+        ("worktree browse", true, cut.clone(), {
+            let root = root.clone();
+            Box::new(move |d| d.dir_picker.activate(&root))
+        }),
+    ];
+    let mut failures = Vec::new();
+    for (case, worktree, title, open) in &cases {
+        let mut dialog = single_tool_dialog();
+        dialog.worktree_config_mode = *worktree;
+        let (form_top, form_bottom, _) = frame_rows(&draw(&mut dialog));
+        open(&mut dialog);
+        let buf = draw(&mut dialog);
+        let text = crate::tui::dialogs::test_render::text(&buf);
+        let (top, bottom, boxes) = frame_rows(&buf);
+        let dialog_name = if *worktree {
+            "Worktree Configuration"
+        } else {
+            "New Session"
+        };
+        let (starts, ends) = (
+            format!(" {dialog_name} \u{203a} {}", title.0),
+            format!("{} ", title.1),
+        );
+        let form_row = if *worktree {
+            "Base Branch"
+        } else {
+            "More options"
+        };
+        let mut wrong = Vec::new();
+        if boxes != 1 {
+            wrong.push(format!("{boxes} boxes drawn"));
+        }
+        let row = text.lines().nth(top).unwrap_or_default();
+        let titled = row
+            .find(&starts)
+            .is_some_and(|at| row[at + starts.len() - title.0.len()..].contains(&ends));
+        if !titled {
+            wrong.push(format!("top border lacks {starts:?} ... {ends:?}: {row}"));
+        }
+        if top != form_top {
+            wrong.push(format!("top edge moved from row {form_top} to {top}"));
+        }
+        if bottom < form_bottom {
+            wrong.push(format!("shorter than the form ({bottom} < {form_bottom})"));
+        }
+        if text.contains(form_row) {
+            wrong.push(format!(
+                "the form's {form_row:?} row shows behind the picker"
+            ));
+        }
+        if !wrong.is_empty() {
+            failures.push(format!("{case}: {}", wrong.join("; ")));
+        }
+    }
+    assert!(failures.is_empty(), "{}", failures.join("\n"));
+
+    // Nine recent projects grow the short form downward to the picker's usual eight rows.
+    let mut dialog = single_tool_dialog();
+    let (form_top, form_bottom,
```

---

### Incident Patch 3: `e31fa118` (2026-12-10)
**Commit Message**: fix(omp): capture a positional startup prompt and stop replaying it (#6229)

* fix(omp): capture a positional startup prompt and stop replaying it

An `omp` launch that carried a positional prompt in `--extra-args` failed
managed-argument attestation, so native execution resolution fell back
without a capture plan: AoE minted a tombstone capture generation,
captured no session id, and a restart started a new conversation that
re-sent the prompt. A bare OMP word is a turn, not a store selector, so
attest it, and drop the startup turns when a launch resumes the
conversation that already received them.

Closes #5487

🤖 Generated with Codebuff
Co-Authored-By: Codebuff <[REDACTED_EMAIL]>

* fix(omp): classify every documented OMP switch when stripping prompts

The strip step fails open on unknown switches so a new value-taking flag
still keeps its value, which left a prompt after a valueless switch the
tables lacked. Checked against `omp --help` 18.16.0, add the four
valueless switches and the six value-taking flags that were missing.

🤖 Generated with Codebuff
Co-Authored-By: Codebuff <[REDACTED_EMAIL]>

* test(e2e): assert the resumed OMP generation after a restart

The fake OMP pub

**File**: `docs/guides/session-resume.md` (modified, +1/-1)
```diff
@@ -44,7 +44,7 @@ Literal leading `NAME=value` assignments and a shell-quoted executable are suppo
 - **Claude:** on a host launch, the store its conversation recorded, a declared `agent_config_dir`, the resolved `CLAUDE_CONFIG_DIR`, or the default Claude store; a sandboxed session takes a per-session child of the entry instead. A recorded conversation store outranks a conflicting configuration-directory setting; see [Swapping the engine on a restart](#swapping-the-engine-on-a-restart). Managed arguments allow namespace-neutral `--mcp-config` with one or more files or JSON strings, and zero-arity `--strict-mcp-config`, per the [Claude CLI reference](https://code.claude.com/docs/en/cli-reference). Extra native session selectors and unsupported configuration-routing options remain refused.
 - **Codex:** a local host-readable `CODEX_HOME`, file-backed API-key authentication, and local SQLite/thread storage. Cloud, keyring, profile, project-routing, managed-policy, and host macOS contexts are not currently proven. On a host whose only gap is macOS managed preferences or its credentials (ChatGPT login, keyring, no `auth.json`), a Default restart still runs `codex resume <uuid>` when every rollout of that exact ID found under the store's `sessions/YYYY/MM/DD` directories is a root thread (not a subagent) that records the session's working directory. A sandbox with those credentials gets the same check against its private store and container workdir; legacy shared stores and wrappers refuse. A store with more than 1,048,576 entries under `sessions/` cannot be checked and refuses. A `config_toml_base64` or `requirements_toml_base64` value in the `com.openai.codex` preference domain, forced or not, can route the store, so it refuses, as do a profile, project routing, a remote thread store, and, on a host, `session.agent_config_dir`.
 - **OpenCode:** an explicit `OPENCODE_DB`, or the common database when `OPENCODE_DISABLE_CHANNEL_DB` is already enabled. Sandboxed explicit resume requires a host-readable database mount; the target working directory is still validated inside the container. Target routing is read only from the session table selected by the prepared executable's verified release/build identity. An inactive table cannot supply a missing target or override its working directory or workspace. A workspace-routed target or different stored working directory is refused. Managed current-generation launches and resumes use `--standalone` so an existing background service cannot redirect them to another database.
-- **Pi and OMP:** the verified transcript and exact store. Recovery uses `--store` with the transcript file. A Pi row that has an id but no recorded transcript path looks for `<timestamp>_<id>.jsonl` in the store, then resumes it with `--session <path>`. OMP also verifies its stored working directory and pins the resolved profile.
+- **Pi and OMP:** the verified transcript and exact store. Recovery uses `--store` with the transcript file. A Pi row that has an id but no recorded transcript path looks for `<timestamp>_<id>.jsonl` in the store, then resumes it with `--session <path>`. OMP also verifies its stored working directory and pins the resolved profile. A positional OMP word is a startup turn, not a store selector, so `--extra-args '"start on the parser bug"'` still attests the launch. A relaunch of the conversation that already received that turn drops it rather than sending it again; an id supplied with `aoe session set-session-id` and a `--fork-from` child have not received it, so their first launch keeps the turn. A restart sends a turn only when its edit supplies a new one: adding or rewording a positional word in the session's arguments or stored command does, and so does an edit that leaves a word unchanged but makes it positional (here `omp --model` with arguments `haiku` becomes `omp --model sonnet` with the same arguments). Clearing the Command field runs the agent's default command and changes no turn. An edit that leaves the turn alone and changes only flags (`--model haiku 'fix it'` to `--model sonnet 'fix it'`) still drops it.
 - **Gemini, Cursor, Kimi, and Copilot:** their native config/share/home store inputs. AoE does not combine unrelated environment roots.
 - **Prime:** the resolved agent root and session directory, including a verified `--cwd`. A declared wrapper can resume an explicitly bound conversation but does not gain capture or fork capability.
 - **Hermes:** an explicitly declared configuration root and local `state.db`. Stored lineage and working directory must match the launch context.
```

**File**: `src/server/api/sessions/lifecycle.rs` (modified, +445/-6)
```diff
@@ -2609,6 +2609,164 @@ pub(super) fn account_swap_refusal(
     }
 }
 
+/// One argument string a restart replaced, as the value the restart admitted and the one
+/// it superseded.
+struct ReplacedArgument {
+    admitted: String,
+    previous: String,
+}
+
+/// The startup turn a restart substitutes for the one its conversation received.
+#[derive(Default)]
+struct ReplacedLaunch {
+    /// The halves whose text the launch must keep because they contribute a new turn.
+    keep_extra_args: bool,
+    keep_command: bool,
+    /// The values to put back if the launch never creates a pane, for the supplied halves
+    /// that changed. A command edit can make an unchanged argument positional, and only
+    /// restoring the edit lets a retry owe that turn again.
+    previous_extra_args: Option<String>,
+    previous_command: Option<String>,
+}
+
+/// Which of a restart's supplied fields carry a startup turn its conversation has not
+/// received, and what to restore if that launch stops before its pane.
+///
+/// The two launches are compared whole, so moving the same turn between the command and the
+/// extra arguments is not a replacement, and an option one half leaves pending still owns the
+/// first word of the other. `outgoing.0` is the effective command, so a row that stores none
+/// is read as the agent's default one rather than as unreadable text, and a cleared override
+/// reads as `default_command`, the launch it actually runs. `stored_command` is what a
+/// rollback puts back, so a row that stored no override does not adopt the default one.
+fn replaced_launch_fields(
+    outgoing: (&str, &str),
+    stored_command: &str,
+    default_command: &str,
+    body: &crate::daemon::RestartSessionBody,
+) -> ReplacedLaunch {
+    if body.command_override.is_none() && body.extra_args.is_none() {
+        return ReplacedLaunch::default();
+    }
+    let command = match body.command_override.as_deref() {
+        None => outgoing.0,
+        Some("") => default_command,
+        Some(command) => command,
+    };
+    let candidate = (command, body.extra_args.as_deref().unwrap_or(outgoing.1));
+    if !crate::session::capture::replaces_startup_turn(outgoing, candidate) {
+        return ReplacedLaunch::default();
+    }
+    let (keep_extra_args, keep_command) =
+        crate::session::capture::changed_startup_fields(outgoing, candidate);
+    ReplacedLaunch {
+        keep_extra_args,
+        keep_command,
+        previous_extra_args: body.extra_args.is_some().then(|| outgoing.1.to_owned()),
+        previous_command: body
+            .command_override
+            .is_some()
+            .then(|| stored_command.to_owned()),
+    }
+}
+
+/// Record that a launch substitutes a startup turn its row had not delivered, so
+/// `launch_extra_args` and `launch_base_command` keep it, and remember the superseded values
+/// for a launch that stops before it creates its pane.
+fn record_replaced_arguments(
+    started: &mut Instance,
+    keep: (bool, bool),
+    previous: (Option<String>, Option<String>),
+) {
+    started.extra_args_replaced = keep.0;
+    started.replaced_extra_args = previous.0;
+    started.command_replaced = keep.1;
+    started.replaced_command = previous.1;
+}
+
+/// Put back the arguments a restart replaced when that restart's launch fails before it
+/// creates a pane, taking the admitted values from the row as the restart left it.
+fn restore_replaced_arguments(
+    started: &mut Instance,
+    generation: u64,
+    store: &dyn crate::session::SessionStore,
+) {
+    let replaced_extra_args = started
+        .replaced_extra_args
+        .take()
+        .map(|previous| ReplacedArgument {
+            admitted: started.extra_args.clone(),
+            previous,
+        });
+    let replaced_command = started
+        .replaced_command
+        .take()
+        .map(|previous| ReplacedArgument {
+            admitted: started.command.clone(),
+            previous,
+        });
+    restore_undelivered_arguments(
+        started,
+        replaced_extra_args,
+        replaced_command,
+        generation,
+        store,
+    );
+}
+
+/// Put back the arguments a restart replaced when the launch it admitted never created a pane.
+///
+/// Nothing delivered that prompt, so the row keeps describing the launch its conversation
+/// last ran with and a retry of the same restart still owes it. The writes are conditional on
+/// `generation` owning the row and the row still carrying `admitted`, because hooks run
+/// without the lifecycle lock: a superseded launch must not overwrite a newer restart's
+/// arguments.
+fn restore_undelivered_arguments(
+    started: &mut Instance,
+    replaced_extra_args: Option<ReplacedArgument>,
+    replaced_command: Option<ReplacedArgument>,
+    generation: u64,
+    store: &dyn crate::session::SessionStore,
+) {
+    if replaced_extra_args.is_none() && replaced_command.is_none() {
+        return;
+    }
+    if let Some(replaced) = &rep
```

**File**: `src/server/api/sessions/tests.rs` (modified, +352/-0)
```diff
@@ -20435,3 +20435,355 @@ async fn a_structured_row_shelved_after_the_early_check_gets_the_shelved_refusal
 async fn a_terminal_row_shelved_after_the_early_check_gets_the_shelved_refusal() {
     shelved_after_the_early_check_gets_the_shelved_refusal(false).await;
 }
+
+/// A restart that replaces the arguments supplies a startup prompt only its launch can
+/// deliver. When the pre-launch hook fails the launch never starts, so the replacement is
+/// not recorded as delivered: the row keeps the arguments its conversation last ran with and
+/// retrying the same body still owes the prompt.
+#[cfg(unix)]
+#[tokio::test]
+#[serial_test::serial]
+async fn a_restart_that_fails_before_its_launch_keeps_a_replaced_command_owed() -> anyhow::Result<()>
+{
+    let _home = crate::session::test_support::isolate_app_dir();
+    let _shell = crate::session::test_support::EnvGuard::set(&[("SHELL", which::which("sh")?)]);
+    crate::session::config::update_config(|c| {
+        c.host_hooks.before_session = vec!["exit 7".into()];
+    })?;
+    let project = tempfile::tempdir()?;
+    let profile = crate::session::config::effective_profile("");
+    let bin = tempfile::tempdir()?;
+    let _path = crate::session::test_support::install_login_shell_path_command(
+        bin.path(),
+        "omp",
+        "#!/bin/sh\nexit 0\n",
+    );
+    let mut row = Instance::new("owed command", project.path().to_str().unwrap());
+    row.id = "owed-command".into();
+    row.source_profile = profile.clone();
+    row.tool = "omp".into();
+    row.command = "omp --model haiku".into();
+    row.status = Status::Stopped;
+    crate::server::test_support::seed_instances_on_disk_for_test(&profile, vec![row.clone()]);
+    let state = crate::server::test_support::build_test_app_state(vec![row.clone()]);
+    crate::server::test_support::refresh_canonical_metadata_for_test(&state).await;
+
+    for attempt in 1..=2 {
+        let body = crate::daemon::RestartSessionBody {
+            command_override: Some("omp --model haiku fix-the-parser".into()),
+            ..Default::default()
+        };
+        let response = restart_session(
+            State(state.clone()),
+            Path(row.id.clone()),
+            Ok(Some(Json(body))),
+        )
+        .await
+        .into_response();
+        let status = response.status();
+        let body = axum::body::to_bytes(response.into_body(), usize::MAX).await?;
+        let body: serde_json::Value = serde_json::from_slice(&body).unwrap_or_default();
+        assert_eq!(
+            status,
+            StatusCode::INTERNAL_SERVER_ERROR,
+            "attempt {attempt}: the failing pre-launch hook fails the launch: {body}"
+        );
+        assert_eq!(body["error"], "start_failed", "attempt {attempt}: {body}");
+        let stored = crate::session::Storage::open_unwatched(&profile)?.load()?;
+        let stored = stored.iter().find(|row| row.id == "owed-command").unwrap();
+        assert_eq!(
+            stored.command, "omp --model haiku",
+            "attempt {attempt} recorded a prompt no launch delivered"
+        );
+    }
+    Ok(())
+}
+
+#[cfg(unix)]
+#[tokio::test]
+#[serial_test::serial]
+async fn a_restart_that_fails_before_its_launch_keeps_the_prompt_owed() -> anyhow::Result<()> {
+    let _home = crate::session::test_support::isolate_app_dir();
+    let _shell = crate::session::test_support::EnvGuard::set(&[("SHELL", which::which("sh")?)]);
+    crate::session::config::update_config(|c| {
+        c.host_hooks.before_session = vec!["exit 7".into()];
+    })?;
+    let project = tempfile::tempdir()?;
+    let profile = crate::session::config::effective_profile("");
+    let bin = tempfile::tempdir()?;
+    let _path = crate::session::test_support::install_login_shell_path_command(
+        bin.path(),
+        "omp",
+        "#!/bin/sh\nexit 0\n",
+    );
+    let mut row = Instance::new("owed prompt", project.path().to_str().unwrap());
+    row.id = "owed-prompt".into();
+    row.source_profile = profile.clone();
+    row.tool = "omp".into();
+    row.extra_args = "--model haiku".into();
+    row.status = Status::Stopped;
+    crate::server::test_support::seed_instances_on_disk_for_test(&profile, vec![row.clone()]);
+    let state = crate::server::test_support::build_test_app_state(vec![row.clone()]);
+    crate::server::test_support::refresh_canonical_metadata_for_test(&state).await;
+
+    for attempt in 1..=2 {
+        let body = crate::daemon::RestartSessionBody {
+            extra_args: Some("--model haiku fix-the-parser".into()),
+            ..Default::default()
+        };
+        let response = restart_session(
+            State(state.clone()),
+            Path(row.id.clone()),
+            Ok(Some(Json(body))),
+        )
+        .await
+        .into_response();
+        let status = response.status();
+        let body = axum::body::to_bytes(response.into_body(), usize::MAX).await?;
+        let body: serde_json::Value = serde_json::from_slice(&body)
```

**File**: `src/server/session_service.rs` (modified, +5/-1)
```diff
@@ -7551,12 +7551,16 @@ ready_markers = ["ask anything"]
         assert_eq!(inst.ready_markers(), ["ask anything"]);
 
         let pane = start_terminal_pane(&inst, "echo 'ask anything'; exec sh", false);
+        // Both conditions, because the fixture's own `sh -c` reports as a shell before it
+        // prints the marker or execs the shell the pane settles on.
+        let pane_id = crate::tmux::test_helpers::only_pane_id(pane.name());
+        let shell = crate::tmux::test_helpers::wait_for_pane_shell(&pane_id);
         wait_for_pane(&pane, |screen| screen.contains("ask anything"));
         assert!(
             crate::server::api::sessions::ready_agent_session_for_automatic_input(&inst)
                 .unwrap()
                 .is_none(),
-            "a shell is not the agent, even with its marker on screen"
+            "a shell ({shell}) is not the agent, even with its marker on screen"
         );
     }
 
```

**File**: `src/session/capture/omp/mod.rs` (modified, +4/-1)
```diff
@@ -23,7 +23,10 @@ pub(crate) use layout::{
     omp_host_routing_environment, resolve_omp_store_layout_in_container_with_environment,
     resolve_omp_store_layout_with_environment,
 };
-pub(crate) use options::{reject_omp_secret_args, OmpCliCaptureOptions};
+pub(crate) use options::{
+    changed_startup_fields, reject_omp_secret_args, replaces_startup_turn, strip_startup_messages,
+    strip_startup_prompt, OmpCliCaptureOptions,
+};
 
 const COMMAND_TIMEOUT: Duration = Duration::from_secs(5);
 const MAX_DOTENV_BYTES: usize = 1024 * 1024;
```

**File**: `src/session/capture/omp/options.rs` (modified, +566/-58)
```diff
@@ -89,6 +89,276 @@ impl OmpCliCaptureOptions {
     }
 }
 
+/// Drops the positional messages OMP sends as turns. A relaunch of a conversation
+/// that already received them would deliver the prompt again.
+///
+/// `command` is the stored launch command these arguments extend, so both sides
+/// are parsed as one argument list: a trailing option takes the first word here
+/// as its value (`omp --model` + `haiku 'hi'`), unless that word is flag-shaped
+/// and the option does not accept one (`omp --plan` + `--model haiku 'hi'`, where
+/// `--model` keeps its own value).
+///
+/// `None` means the argv could not be read, so the caller keeps it verbatim.
+/// Everything after `--` is a message, matching `OmpCliCaptureOptions::parse`.
+pub(crate) fn strip_startup_messages(command: &[String], extra_args: &str) -> Option<String> {
+    let words = inspect_shell_syntax(extra_args).ok()?;
+    let argv = shell_words::split(extra_args).ok()?;
+    if words.len() != argv.len() {
+        return None;
+    }
+    let boundary = command.len();
+    let mut kept: Vec<&str> = Vec::new();
+    let mut pending: Option<&str> = None;
+    let mut index = 0;
+    while index < boundary + argv.len() {
+        let (word, raw) = boundary_word(command, extra_args, &argv, &words, index);
+        if let Some(flag) = pending {
+            pending = None;
+            if omp_flag_takes_value(flag, Some(word)) {
+                if index >= boundary {
+                    kept.push(raw);
+                }
+                index += 1;
+                continue;
+            }
+        }
+        if word == "--" {
+            break;
+        }
+        if !word.starts_with('-') || word == "-" {
+            index += 1;
+            continue;
+        }
+        if index >= boundary {
+            kept.push(raw);
+        }
+        pending = Some(word);
+        index += 1;
+    }
+    Some(kept.join(" "))
+}
+
+/// `command` with the positional messages `program` reads as turns removed, keeping the
+/// assignment prefix, the program word, every option and every option value with its
+/// original quoting.
+///
+/// A stored command can carry the prompt itself (`omp --model haiku 'review this'`), which
+/// `strip_startup_messages` never sees because it only rewrites the appended arguments.
+/// Positional words are dropped wherever they sit after the program, so
+/// `omp 'hello' --thinking high` keeps its flag and loses the turn.
+///
+/// The program word matches by file name, so a declaration with a path-valued command
+/// (`/opt/bin/omp`) is the same agent as `omp`.
+///
+/// `None` means the argv could not be read, or the program word is not `program`: a wrapper
+/// (`env FOO=1 omp 'hi'`) hides the agent's own argv, so the caller keeps it verbatim rather
+/// than guess which of the wrapper's words are messages.
+pub(crate) fn strip_startup_prompt(command: &str, program: &str) -> Option<String> {
+    let words = inspect_shell_syntax(command).ok()?;
+    let argv = shell_words::split(command).ok()?;
+    if words.len() != argv.len() || argv.is_empty() {
+        return None;
+    }
+    let raw = |index: usize| &command[words[index].start..words[index].end];
+    let mut program_word = 0;
+    while argv
+        .get(program_word)
+        .is_some_and(|word| is_assignment(word))
+    {
+        program_word += 1;
+    }
+    let word = argv.get(program_word)?;
+    if program_name(word) != program_name(program) {
+        return None;
+    }
+    let mut kept: Vec<&str> = (0..=program_word).map(raw).collect();
+    let mut pending: Option<&str> = None;
+    let mut index = program_word + 1;
+    while index < argv.len() {
+        let word = argv[index].as_str();
+        if let Some(flag) = pending {
+            pending = None;
+            if omp_flag_takes_value(flag, Some(word)) {
+                kept.push(raw(index));
+                index += 1;
+                continue;
+            }
+        }
+        if word == "--" {
+            break;
+        }
+        // Positional words are turns this relaunch must not send again; only the
+        // option that owns them keeps them.
+        if word.starts_with('-') && word != "-" {
+            kept.push(raw(index));
+            pending = Some(word);
+        }
+        index += 1;
+    }
+    Some(kept.join(" "))
+}
+
+/// The two halves that make up a launch's argv: the stored command and the arguments appended
+/// to it.
+pub(crate) type LaunchText<'a> = (&'a str, &'a str);
+
+/// Whether `candidate` supplies a startup turn `previous` did not, which only the new launch
+/// can deliver.
+///
+/// Each half is read against its launch's other half, so an option the command leaves pending
+/// still owns the first appended word. A restart that only edits how the launch runs
+/// (`--model haiku 'fix it'` to `--model sonnet 'fix it'`) keeps the same turn, so the
+/// relaunch still drops the one the conversation already received. An unreadable launch falls
+/
```

**File**: `src/session/instance/accessors.rs` (modified, +5/-0)
```diff
@@ -78,6 +78,11 @@ impl Instance {
             resume_probe_failed_sid: None,
             resume_intent: ResumeIntent::Default,
             force_fresh_next_launch: false,
+            extra_args_replaced: false,
+            replaced_extra_args: None,
+            command_replaced: false,
+            replaced_command: None,
+            launch_created_pane: false,
             recovered_fork_child: None,
             source_profile: String::new(),
             notify_on_waiting: None,
```

**File**: `src/session/instance/execution.rs` (modified, +44/-0)
```diff
@@ -3075,6 +3075,14 @@ fn managed_argument_policy(agent: &AgentDef<'_>) -> ManagedArgumentPolicy {
     }
 }
 
+/// Whether a managed agent reads a bare word as a turn, by the same rule
+/// `managed_argument_policy` applies: its declared capture backend first, then its name.
+/// Session launch filtering and managed validation share this so a launch is validated under
+/// one grammar and rewritten under the same one.
+pub(super) fn follows_omp_argv_contract(agent: &AgentDef<'_>) -> bool {
+    managed_argument_policy(agent) == ManagedArgumentPolicy::Omp
+}
+
 /// The resume contract a recorded binding answers to: whether its identity
 /// declares resume, and the capture backend that identity names.
 fn resume_contract(
@@ -3117,6 +3125,12 @@ pub(super) fn validate_managed_arguments(
     let mut session_dir = None;
     while index < words.len() {
         let word = &words[index];
+        // OMP sends a bare word as a turn and selects no store with it, so a
+        // positional startup prompt stays attestable.
+        if policy == ManagedArgumentPolicy::Omp && !word.starts_with('-') {
+            index += 1;
+            continue;
+        }
         let (key, inline) = word
             .split_once('=')
             .map_or((word.as_str(), None), |(key, value)| (key, Some(value)));
@@ -3475,6 +3489,13 @@ impl ConversationState {
             ResumeIntent::Default => self.session_id.is_some(),
         }
     }
+
+    /// Whether this launch re-delivers a startup prompt that a conversation
+    /// already received. An explicit `Use` or `Fork` target has not been launched
+    /// with it yet, so its positional word is a new turn, not a replay.
+    pub(crate) fn replays_startup_prompt(&self) -> bool {
+        matches!(self.intent, ResumeIntent::Default) && self.session_id.is_some()
+    }
 }
 
 impl Instance {
@@ -5861,6 +5882,29 @@ sandbox = "unsupported"
         }
     }
 
+    #[test]
+    fn managed_omp_startup_message_is_attested() {
+        let agent = crate::agents::get_agent("omp").unwrap();
+        for (arguments, allowed) in [
+            ("--model haiku 'Reply with exactly: ok'", true),
+            ("hello there", true),
+            // A delimiter is not a managed argument, so a stored command or argument list
+            // that carries one is refused before launch filtering can read a word after it
+            // as a turn.
+            ("-- 'Reply with exactly: ok'", false),
+            ("--resume abc123", false),
+            ("--no-session", false),
+            ("--settings foreign.json", false),
+        ] {
+            let words = shell_words::split(arguments).unwrap();
+            assert_eq!(
+                validate_managed_arguments(agent, &words).is_ok(),
+                allowed,
+                "{arguments}"
+            );
+        }
+    }
+
     #[test]
     fn managed_thinking_option_is_accepted_for_pi_only() {
         for (name, arguments, allowed) in [
```

#### Recent Merged Pull Requests:
- **PR #6878** (closed): probe: does the core-rest stack headroom fix #6818 (@athal7)
- **PR #6862** (2026-12-11): feat(web): open the New Session form with More options folded (@njbrake)
- **PR #6861** (2026-12-11): feat(tui): show Title on the New Session dialog without unfolding More options (@njbrake)
- **PR #6860** (2026-12-11): fix(tui): draw the sidebar's web link as a quiet hint, not a highlight (@njbrake)
- **PR #6849** (2026-12-11): fix(web): raise the Profile override hooks badge to 7:1 contrast (@klubrake)
- **PR #6846** (2026-12-11): feat(tui): link to the web dashboard from the sidebar header, title the preview by session (@njbrake)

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

## X. web): redial dead sockets when a suspended page resumes

**RULE**:
When implementing operations in `web/src/hooks/domEvents.ts`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in agent-of-empires/agent-of-empires. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `fddb33d6`: web): redial dead sockets when a suspended page resumes. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `web/src/hooks/domEvents.ts`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
// A resume fires visibilitychange, pageshow and online together; only the first may redial.
export const RESUME_DIAL_GRACE_MS = 2000;
// A shorter hide leaves a socket intact, so replacing it would cost a resync and its pane claim.
export const RESUME_HIDDEN_MIN_MS = 5000;

/** Whether a page hidden at `hiddenAt` (0 while visible) stayed hidden long enough to be suspended. */
export function hiddenLongEnough(hiddenAt: number): boolean {
  return hiddenAt !== 0 && Date.now() - hiddenAt >= RESUME_HIDDEN_MIN_MS;
}

```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `fddb33d6` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

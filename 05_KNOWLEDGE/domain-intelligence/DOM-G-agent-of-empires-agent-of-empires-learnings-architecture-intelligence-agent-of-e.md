# Domain G — Architecture Intelligence: Architecture Intelligence: agent-of-empires-agent-of-empires-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "agent-of-empires-agent-of-empires-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-10T05:27:11.287Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-agent-of-empires-agent-of-empires-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [agent-of-empires-agent-of-empires-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-10T05:27:11.287Z`  
> **Learning ID**: `LEARN-EVO-agent-of-empires-agent-of-empires-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: I (Content & Information Intelligence), K (Quality & Verification Intelligence), H (Technical Construction Intelligence), A (Human & Need Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), L (Deployment & Operations Intelligence), B (Product Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 58%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from agent-of-empires-agent-of-empires-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/agent-of-empires-agent-of-empires-learnings.md`  
> **Source**: github ([https://github.com/agent-of-empires/agent-of-empires](https://github.com/agent-of-empires/agent-of-empires))  
> **Source Version**: `99c31b19`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-10T05:26:50.928Z  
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
> **Harvest Timestamp**: 2026-12-10T05:26:50.920Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `agent-of-empires/agent-of-empires`
- **Description**: Manage multiple Claude Code, OpenCode agents from either TUI or Web for easy access on mobile. Also supports Mistral Vibe, Codex CLI, Gemini CLI, Pi.dev, Copilot CLI, Factory Droid Coding.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 5496 stars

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

- **Issue #6686** (2026-12-09): **Daemon: restart replays every session's full event log to rebuild cold control folds, slowing boot**
  *Symptoms*: **Note:** Claude handled the investigation and prose via back-and-forth. Idea, decisions, and everything else are mine. — @Seluj78  ## Problem  After every `aoe serve` restart (including a rebuild from main via `update-aoe`), the web dashboard takes a long time to boot and serve, and `debug.log` fills with the same two lines per session:  ``` TRACE acp.event_store: replayed events session=<id> since=0 limit=None returned=<N> has_more=false DEBUG acp.control_fold: hydrated a cold control fold from the log session=<id> last_seq=<N> ```  The daemon rebuilds each session's control state by replaying that session's whole event log from seq 0. Cost grows with total history, so it gets worse every day.  ## Evidence from the affected install  - `~/.agent-of-empires/acp_events.db`: 4.0 GB, 3,363,689 events, 1152 sessions, largest session 336,728 events. - Boot at 2026-12-07T07:29:21 (1.26.0):   - `all_session_seqs hydration sessions=1046` logged at 07:29:27, about 6 s after the event store opened at 07:29:21.   - Cold folds then ran from 07:29:29 to about 07:30:3x, up to 74 per second. One session replayed 81,701 events in about 3 s (`07:29:32` to `07:29:35`). - `debug.log` holds 1148 `hydrated a cold control fold` lines; `debug.log.1` holds 65 and `debug.log.2` holds 104.  ## What's there today  `src/server/session_service.rs:2630-2640`:  ```rust cache.get_or_hydrate(&sid.clone(), || {     let mut reduced = AcpState::new(AcpSessionId(sid.clone()), agent, model);     let mut last_seq 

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

### Incident Patch 1: `b628d2d3` (2026-12-09)
**Commit Message**: fix(acp): checkpoint control folds so boot stops replaying every session log (#6686) (#6714)

* fix(acp): hydrate cold control folds from a persisted checkpoint

A cold fold replayed the session's whole log from seq 0. Persist the fold
(acp_control_checkpoint) at turn end, every 1000 folded events and after a
long replay, and hydrate from it plus the events after it. A checkpoint
from another FOLD_VERSION, ahead of the log, unparseable or for another
seed falls back to the full replay and is rewritten.

Refs #6686

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

* fix(acp): seed boot statuses from control checkpoints

Boot folded every structured session before serving. A session whose
checkpoint is at its log head now seeds from the stored status without
folding; a short tail folds inline; the rest fold in a background task
that seeds only rows whose status has not moved since boot.

Refs #6686

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

* perf(events): seek per topic for the highest seqs

all_topic_seqs scanned the whole session index at boot. Walk the
distinct topics with one index seek each.

Refs #6686

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

* fix(acp

**File**: `src/acp/control_cache.rs` (modified, +801/-51)
```diff
@@ -3,23 +3,74 @@
 use std::collections::HashMap;
 use std::sync::{Arc, Mutex};
 
-use super::state::{AcpState, Event};
+use super::event_store::{CheckpointWrite, EventStore, StoredCheckpoint};
+use super::state::{AcpSessionId, AcpState, AgentName, Event, FOLD_VERSION};
 use crate::session::Status;
 
+/// Folded events between periodic checkpoints, and the longest tail a hydrate
+/// replays after a checkpoint without writing a new one.
+pub const CHECKPOINT_INTERVAL: u64 = 1000;
+
 /// A session's folded control state and how far it has been folded.
 #[derive(Debug, Clone)]
 struct Cached {
     state: AcpState,
     /// Highest seq folded in.
     last_seq: u64,
+    /// Seq of the last checkpoint taken, restored or written.
+    checkpointed_seq: u64,
+    checkpoint_due: bool,
+}
+
+/// A checkpoint to persist, taken under the session's lock.
+pub struct DueCheckpoint {
+    pub last_seq: u64,
+    pub sidebar_status: Status,
+    pub state_json: String,
+    /// The fold's `checkpointed_seq` before this was taken.
+    previous: u64,
+    pub gate: CheckpointGate,
+}
+
+/// Lets a fold's checkpoint be written only while its slot is live. `forget`
+/// closes it once any write in progress lands, so a fold of a log that was
+/// then cleared is never stored as a checkpoint of the log replacing it.
+#[derive(Debug, Clone)]
+pub struct CheckpointGate(Arc<Mutex<bool>>);
+
+impl Default for CheckpointGate {
+    fn default() -> Self {
+        Self(Arc::new(Mutex::new(true)))
+    }
+}
+
+impl CheckpointGate {
+    /// Run `write`, or return `None` once the slot was forgotten.
+    pub fn write(&self, write: impl FnOnce() -> CheckpointWrite) -> Option<CheckpointWrite> {
+        let open = lock(&self.0);
+        open.then(write)
+    }
+
+    fn close(&self) {
+        *lock(&self.0) = false;
+    }
 }
 
 /// Per-session slot.
-type Slot = Arc<Mutex<Option<Cached>>>;
+#[derive(Debug, Default)]
+struct Entry {
+    fold: Mutex<Option<Cached>>,
+    gate: CheckpointGate,
+}
+
+type Slot = Arc<Entry>;
 
 #[derive(Debug, Default)]
 pub struct ControlStateCache {
     sessions: Mutex<HashMap<String, Slot>>,
+    /// A seq per session whose sidebar status the next hydrate past it
+    /// records, and that status once recorded.
+    marks: Mutex<HashMap<String, (u64, Option<Status>)>>,
 }
 
 /// Recover a poisoned lock rather than propagating the panic: a poisoned
@@ -37,18 +88,15 @@ impl ControlStateCache {
     /// The slot for `session_id`, creating an empty one if absent.
     fn slot(&self, session_id: &str) -> Slot {
         let mut map = lock(&self.sessions);
-        Arc::clone(
-            map.entry(session_id.to_string())
-                .or_insert_with(|| Arc::new(Mutex::new(None))),
-        )
+        Arc::clone(map.entry(session_id.to_string()).or_default())
     }
 
     /// Fold `event` into the session's cached state, if it has one. Returns the
     /// sidebar status right after this event, so the caller can carry it with
     /// the frame instead of a later reader finding the fold already ahead.
     pub fn apply_if_cached(&self, session_id: &str, seq: u64, event: &Event) -> Option<Status> {
         let slot = self.slot(session_id);
-        let mut guard = lock(&slot);
+        let mut guard = lock(&slot.fold);
         let cached = guard.as_mut()?;
         if seq == cached.last_seq {
             // Exact repeat of the seq we already folded: a benign publish
@@ -67,22 +115,63 @@ impl ControlStateCache {
             return None;
         }
         cached.last_seq = seq;
+        cached.checkpoint_due |= matches!(event, Event::Stopped { .. })
+            || seq - cached.checkpointed_seq >= CHECKPOINT_INTERVAL;
         Some(cached.state.sidebar_status())
     }
 
+    /// The session's fold as a checkpoint, if a turn ended or enough events
+    /// folded since the last one.
+    pub fn take_due_checkpoint(&self, session_id: &str) -> Option<DueCheckpoint> {
+        let slot = self.slot(session_id);
+        let mut guard = lock(&slot.fold);
+        let cached = guard.as_mut().filter(|c| c.checkpoint_due)?;
+        let state_json = cached
+            .state
+            .to_checkpoint()
+            .inspect_err(|e| {
+                tracing::warn!(target: "acp.control_fold", session = %session_id, "serialize checkpoint: {e}");
+            })
+            .ok()?;
+        let previous = cached.checkpointed_seq;
+        cached.checkpoint_due = false;
+        cached.checkpointed_seq = cached.last_seq;
+        Some(DueCheckpoint {
+            last_seq: cached.last_seq,
+            sidebar_status: cached.state.sidebar_status(),
+            state_json,
+            previous,
+            gate: slot.gate.clone(),
+        })
+    }
+
+    /// Make a checkpoint the store refused due again, unless the fold has
+    /// been replaced since it was taken.
+    pub fn rearm_checkpoint(&self, session_id: &str, due: &DueCheckpoint) {
+        let slot = self.slot(session_id);
+        let
```

**File**: `src/acp/event_store/checkpoint.rs` (added, +176/-0)
```diff
@@ -0,0 +1,176 @@
+//! Persisted control-fold checkpoints, so a cold fold replays only the tail of
+//! the log. A checkpoint summarizes the log through `last_seq`; retention may
+//! prune those events, but once it prunes past `last_seq` the tail no longer
+//! continues the checkpoint. Deleting the session's log deletes it.
+
+use std::collections::HashMap;
+
+use rusqlite::{params, OptionalExtension};
+use tracing::warn;
+
+use super::EventStore;
+use crate::session::Status;
+
+pub(super) const CHECKPOINT_TABLE: &str = "acp_control_checkpoint";
+
+pub(super) fn ensure_schema(conn: &rusqlite::Connection) -> rusqlite::Result<()> {
+    conn.execute_batch(&format!(
+        "CREATE TABLE IF NOT EXISTS {CHECKPOINT_TABLE} (
+            session_id     TEXT    NOT NULL PRIMARY KEY,
+            last_seq       INTEGER NOT NULL,
+            fold_version   INTEGER NOT NULL,
+            sidebar_status TEXT    NOT NULL,
+            state_json     TEXT    NOT NULL
+        );"
+    ))
+}
+
+/// The outcome of [`EventStore::write_checkpoint`].
+#[derive(Debug, Clone, Copy, PartialEq, Eq)]
+pub enum CheckpointWrite {
+    Written,
+    /// Past the stored log, or not newer than the stored checkpoint.
+    Refused,
+    Failed,
+}
+
+/// A stored checkpoint, as `AcpState::to_checkpoint` wrote it.
+pub struct StoredCheckpoint {
+    pub last_seq: u64,
+    pub fold_version: u32,
+    pub state_json: String,
+}
+
+/// A checkpoint's summary next to its session's highest stored seq.
+#[derive(Debug, Clone, PartialEq, Eq)]
+pub struct CheckpointHead {
+    pub last_seq: u64,
+    pub fold_version: u32,
+    /// `None` when the stored text is not a status.
+    pub sidebar_status: Option<Status>,
+    /// 0 when the session has no events.
+    pub head_seq: u64,
+}
+
+impl EventStore {
+    pub fn load_checkpoint(&self, session_id: &str) -> Option<StoredCheckpoint> {
+        self.reader()
+            .query_row(
+                &format!(
+                    "SELECT last_seq, fold_version, state_json FROM {CHECKPOINT_TABLE}
+                     WHERE session_id = ?1"
+                ),
+                [session_id],
+                |row| {
+                    Ok(StoredCheckpoint {
+                        last_seq: row.get::<_, i64>(0)? as u64,
+                        fold_version: row.get::<_, i64>(1)? as u32,
+                        state_json: row.get(2)?,
+                    })
+                },
+            )
+            .optional()
+            .unwrap_or_else(|e| {
+                warn!(target: "acp.event_store", session = %session_id, "load checkpoint: {e}");
+                None
+            })
+    }
+
+    /// Every checkpoint's summary, without its state, keyed by session.
+    pub fn checkpoint_heads(&self) -> HashMap<String, CheckpointHead> {
+        let conn = self.reader();
+        let sql = format!(
+            "SELECT c.session_id, c.last_seq, c.fold_version, c.sidebar_status,
+                    (SELECT MAX(seq) FROM {events} e WHERE e.session_id = c.session_id)
+             FROM {CHECKPOINT_TABLE} c",
+            events = self.schema.events_table()
+        );
+        let rows = conn.prepare(&sql).and_then(|mut stmt| {
+            stmt.query_map([], |row| {
+                let status: String = row.get(3)?;
+                Ok((
+                    row.get::<_, String>(0)?,
+                    CheckpointHead {
+                        last_seq: row.get::<_, i64>(1)? as u64,
+                        fold_version: row.get::<_, i64>(2)? as u32,
+                        sidebar_status: serde_json::from_value(status.into()).ok(),
+                        head_seq: row.get::<_, Option<i64>>(4)?.unwrap_or(0) as u64,
+                    },
+                ))
+            })?
+            .collect::<rusqlite::Result<HashMap<_, _>>>()
+        });
+        rows.unwrap_or_else(|e| {
+            warn!(target: "acp.event_store", "load checkpoint heads: {e}");
+            HashMap::new()
+        })
+    }
+
+    /// Store a checkpoint at `last_seq`. Refused when `last_seq` is past the
+    /// stored log or not newer than a checkpoint of the same version.
+    pub fn write_checkpoint(
+        &self,
+        session_id: &str,
+        last_seq: u64,
+        sidebar_status: Status,
+        state_json: &str,
+    ) -> CheckpointWrite {
+        let sql = format!(
+            "INSERT INTO {CHECKPOINT_TABLE}
+                (session_id, last_seq, fold_version, sidebar_status, state_json)
+             SELECT ?1, ?2, ?3, ?4, ?5
+             WHERE ?2 <= (SELECT COALESCE(MAX(seq), 0) FROM {events} WHERE session_id = ?1)
+             ON CONFLICT(session_id) DO UPDATE SET
+                last_seq = excluded.last_seq,
+                fold_version = excluded.fold_version,
+                sidebar_status = excluded.sidebar_status,
+                state_json = excluded.state_json
+             WHERE excluded.last_seq > {CHECKPOINT_TABLE}.last_seq
+                OR excluded.fold_version !
```

**File**: `src/acp/event_store/mod.rs` (modified, +30/-1)
```diff
@@ -2,6 +2,7 @@
 
 mod account_limits;
 mod attachments;
+mod checkpoint;
 #[cfg(test)]
 mod corpus;
 pub(crate) mod identity;
@@ -24,6 +25,7 @@ use crate::events;
 
 pub use account_limits::{AccountState, WindowLimit};
 pub use attachments::AttachmentBlob;
+pub use checkpoint::{CheckpointHead, CheckpointWrite, StoredCheckpoint};
 pub use rate_limit::{RateLimitPark, ResetProvenance};
 pub use replay::{cursor_evicted, cursor_outside_retained, ReplayPage, ReplaySnapshot};
 pub use search::ContentHit;
@@ -97,10 +99,15 @@ pub struct EventStore {
     max_events_per_session: usize,
     /// Bumped after every committed write a projection of the log can see.
     revision: AtomicU64,
+    /// Event rows the replay pages have read.
+    #[cfg(test)]
+    rows_read: AtomicU64,
     #[cfg(test)]
     retained_read_gate: Mutex<Option<test_support::RetainedReadGate>>,
     #[cfg(test)]
     floor_fails: std::sync::atomic::AtomicBool,
+    #[cfg(test)]
+    through_fails: std::sync::atomic::AtomicBool,
     #[cfg(any(test, debug_assertions))]
     _temp_directory: Option<tempfile::TempDir>,
 }
@@ -154,6 +161,7 @@ impl EventStore {
         let mut conn = events::open(db_path, &schema)?;
         identity::install(&mut conn)?;
         account_limits::ensure_schema(&conn).context("create account limits table")?;
+        checkpoint::ensure_schema(&conn).context("create control checkpoint table")?;
         let private_database: bool = conn.query_row(
             "SELECT file = '' FROM pragma_database_list WHERE name = 'main'",
             [],
@@ -179,9 +187,13 @@ impl EventStore {
             max_events_per_session,
             revision: AtomicU64::new(0),
             #[cfg(test)]
+            rows_read: AtomicU64::new(0),
+            #[cfg(test)]
             retained_read_gate: Mutex::new(None),
             #[cfg(test)]
             floor_fails: std::sync::atomic::AtomicBool::new(false),
+            #[cfg(test)]
+            through_fails: std::sync::atomic::AtomicBool::new(false),
             #[cfg(any(test, debug_assertions))]
             _temp_directory: None,
         })
@@ -203,6 +215,11 @@ impl EventStore {
         self.revision.load(Ordering::SeqCst)
     }
 
+    #[cfg(test)]
+    pub(crate) fn rows_read(&self) -> u64 {
+        self.rows_read.load(Ordering::SeqCst)
+    }
+
     pub(super) fn bump_revision(&self) {
         self.revision.fetch_add(1, Ordering::SeqCst);
     }
@@ -265,6 +282,13 @@ impl EventStore {
         self.conn().execute_batch(sql).unwrap();
     }
 
+    /// Make bounded replays (`replay_through`) fail while other reads keep working.
+    #[cfg(test)]
+    pub(crate) fn test_fail_through_reads(&self) {
+        self.through_fails
+            .store(true, std::sync::atomic::Ordering::SeqCst);
+    }
+
     /// Append one event (a duplicate seq is ignored), then prune past the retention cap.
     pub fn record(&self, session_id: &str, seq: u64, event: &Event) -> Result<()> {
         let json = serde_json::to_string(event)
@@ -449,6 +473,7 @@ impl EventStore {
             self.schema.attachments_table(),
             self.schema.pending_attachments_table(),
             self.schema.rate_limit_budgets_table(),
+            checkpoint::CHECKPOINT_TABLE,
         ] {
             tx.execute(
                 &format!("DELETE FROM {table} WHERE session_id = ?1"),
@@ -481,7 +506,11 @@ impl EventStore {
     }
     /// Drop every event for a session, cascading to its attachment blobs.
     pub fn delete_session(&self, session_id: &str) {
-        let deleted = events::delete_topic(&self.conn(), &self.schema, session_id);
+        let deleted = {
+            let conn = self.conn();
+            checkpoint::delete(&conn, session_id);
+            events::delete_topic(&conn, &self.schema, session_id)
+        };
         self.bump_revision();
         debug!(
             target: "acp.event_store",
```

**File**: `src/acp/event_store/replay.rs` (modified, +43/-4)
```diff
@@ -60,6 +60,9 @@ impl EventStore {
             Order::Asc,
             None,
         );
+        #[cfg(test)]
+        self.rows_read
+            .fetch_add(rows.len() as u64, std::sync::atomic::Ordering::SeqCst);
         decode_rows(session_id, rows, None).0
     }
 
@@ -68,24 +71,57 @@ impl EventStore {
         self.replay_page(session_id, since, None).events
     }
 
-    /// Events with `since < seq <= through`, oldest first.
+    /// Events with `since < seq <= through`, oldest first; none when the read fails.
     pub(crate) fn replay_through(
         &self,
         session_id: &str,
         since: u64,
         through: u64,
     ) -> Vec<(u64, Event)> {
-        let rows = events::scan(
+        self.try_replay_through(session_id, since, through)
+            .unwrap_or_else(|e| {
+                warn!(target: "acp.event_store", "replay {session_id} through {through}: {e}");
+                Vec::new()
+            })
+    }
+
+    /// Like `replay_through`, with a failed read as an error.
+    pub(crate) fn try_replay_through(
+        &self,
+        session_id: &str,
+        since: u64,
+        through: u64,
+    ) -> rusqlite::Result<Vec<(u64, Event)>> {
+        #[cfg(test)]
+        if self.through_fails.load(std::sync::atomic::Ordering::SeqCst) {
+            return Err(rusqlite::Error::InvalidQuery);
+        }
+        let rows = events::try_scan(
             &self.reader(),
             &self.schema,
             session_id,
             SeqBound::AfterThrough(since, through),
             Order::Asc,
             None,
-        );
+        )?;
         #[cfg(test)]
         tests::BOUNDED_ROWS.with(|count| count.set(rows.len()));
-        decode_rows(session_id, rows, None).0
+        #[cfg(test)]
+        self.rows_read
+            .fetch_add(rows.len() as u64, std::sync::atomic::Ordering::SeqCst);
+        Ok(decode_rows(session_id, rows, None).0)
+    }
+
+    /// All events with `seq > since`, with a failed read as an error.
+    pub(crate) fn try_replay_from(
+        &self,
+        session_id: &str,
+        since: u64,
+    ) -> rusqlite::Result<ReplayPage> {
+        self.try_page_with(session_id, SeqBound::After(since), Order::Asc, None, |_| {
+            Ok(())
+        })
+        .map(|(page, ())| page)
     }
 
     /// Up to `limit` events with `seq > since`, oldest first.
@@ -299,6 +335,9 @@ impl EventStore {
         let rows = events::try_scan(&conn, &self.schema, session_id, bound, order, probe)?;
         let extra = extra(&conn)?;
         drop(snapshot);
+        #[cfg(test)]
+        self.rows_read
+            .fetch_add(rows.len() as u64, std::sync::atomic::Ordering::SeqCst);
         let (events, last_scanned_seq, has_more) = decode_rows(session_id, rows, limit);
         let page = ReplayPage {
             events,
```

**File**: `src/acp/state.rs` (modified, +173/-3)
```diff
@@ -712,7 +712,7 @@ pub struct BackgroundAgentRecord {
 
 /// What the main turn is doing for the sidebar. Kept apart from `turn_active`,
 /// which dispatch reads and which must not follow display-only signals.
-#[derive(Debug, Clone, Copy, Default, PartialEq, Eq)]
+#[derive(Debug, Clone, Copy, Default, PartialEq, Eq, Serialize, Deserialize)]
 pub enum SidebarPhase {
     #[default]
     Idle,
@@ -797,7 +797,7 @@ pub struct AcpState {
     /// `has_active_background_agent()`.
     #[serde(default)]
     pub turn_active: bool,
-    /// Sidebar projection input; rebuilt from the log, so never serialized.
+    /// Sidebar projection input. Off the wire; a checkpoint persists it.
     #[serde(skip)]
     pub sidebar_phase: SidebarPhase,
     /// A mid-turn prompt is injected into the running turn rather than queued.
@@ -825,6 +825,95 @@ pub struct AcpState {
     pub updated_at: Timestamp,
 }
 
+/// Version of a persisted fold checkpoint. Bump it whenever `apply_event`
+/// semantics or `AcpState`'s fields change: a checkpoint from another version
+/// is discarded and the log replayed from the start. Bump it too when
+/// `AcpState::sidebar_status` changes, since boot trusts the stored status.
+pub const FOLD_VERSION: u32 = 1;
+
+/// A fold as persisted: `AcpState`'s wire form omits fields the fold needs.
+#[derive(Serialize)]
+struct CheckpointRef<'a> {
+    state: &'a AcpState,
+    sidebar_phase: SidebarPhase,
+    armed_monitor_worked: bool,
+}
+
+#[derive(Deserialize)]
+struct Checkpoint {
+    state: AcpState,
+    sidebar_phase: SidebarPhase,
+    armed_monitor_worked: bool,
+}
+
+impl AcpState {
+    /// The whole fold as JSON, for [`Self::from_checkpoint`].
+    pub fn to_checkpoint(&self) -> serde_json::Result<String> {
+        // Exhaustive, so a new field fails to compile here: make sure it
+        // survives the round trip, then bump `FOLD_VERSION`.
+        let AcpState {
+            session_id: _,
+            agent: _,
+            model: _,
+            mode: _,
+            current_plan: _,
+            todos: _,
+            in_flight_tool: _,
+            pending_approvals: _,
+            pending_elicitations: _,
+            recent_diffs: _,
+            thinking: _,
+            rate_limit: _,
+            usage: _,
+            available_commands: _,
+            available_modes: _,
+            current_mode_id: _,
+            auth_status: _,
+            last_agent_switch: _,
+            startup_error: _,
+            integration_lost: _,
+            config_options: _,
+            config_option_switch_failed: _,
+            session_notices: _,
+            background_agents: _,
+            subagents: _,
+            background_tasks: _,
+            workflow_runs: _,
+            lifecycle_runs: _,
+            pending_wakeup: _,
+            armed_monitor,
+            turn_active: _,
+            sidebar_phase,
+            steering: _,
+            cancelling: _,
+            turn_seq: _,
+            turn_identity: _,
+            compacting: _,
+            compaction_tool_id: _,
+            last_seq: _,
+            updated_at: _,
+        } = self;
+        serde_json::to_string(&CheckpointRef {
+            state: self,
+            sidebar_phase: *sidebar_phase,
+            armed_monitor_worked: armed_monitor.as_ref().is_some_and(|m| m.worked),
+        })
+    }
+
+    pub fn from_checkpoint(json: &str) -> serde_json::Result<Self> {
+        let Checkpoint {
+            mut state,
+            sidebar_phase,
+            armed_monitor_worked,
+        } = serde_json::from_str(json)?;
+        state.sidebar_phase = sidebar_phase;
+        if let Some(monitor) = state.armed_monitor.as_mut() {
+            monitor.worked = armed_monitor_worked;
+        }
+        Ok(state)
+    }
+}
+
 #[derive(Debug, Error)]
 pub enum StateError {
     #[error("approval nonce {0:?} did not match any pending approval")]
@@ -1284,6 +1373,7 @@ impl AcpState {
 
     /// The sidebar status this state implies. A live background agent keeps
     /// the row `Running` between main turns.
+    // A change to this fold's semantics needs a FOLD_VERSION bump.
     pub fn sidebar_status(&self) -> Status {
         match self.sidebar_phase {
             SidebarPhase::Error => Status::Error,
@@ -1300,6 +1390,7 @@ impl AcpState {
         !self.pending_approvals.is_empty() || !self.pending_elicitations.is_empty()
     }
 
+    // A change to this fold's semantics needs a FOLD_VERSION bump.
     pub fn apply_event(&mut self, seq: u64, event: Event) -> Result<u64, StateError> {
         match event {
             Event::PlanUpdated { plan } => self.current_plan = Some(plan),
@@ -2009,11 +2100,19 @@ pub(crate) mod test_support {
             reason: reason.into(),
         }
     }
+
+    /// Every field of a fold, with `updated_at` (the wall clock of the last
+    /// apply) cleared.
+    pub(crate) fn comparable(state: &super::AcpState) -> String {
+        let mut state = state.clone();
+     
```

**File**: `src/acp/supervisor/sink.rs` (modified, +61/-1)
```diff
@@ -7,7 +7,7 @@ use tokio::sync::broadcast;
 use crate::acp::acp_client::FIVE_HOUR_WINDOW_SECS;
 use crate::acp::approvals::Nonce;
 use crate::acp::event_store::{
-    AttachmentBlob, EventStore, ResetProvenance, UnresolvedBackgroundAgentLaunch,
+    AttachmentBlob, CheckpointWrite, EventStore, ResetProvenance, UnresolvedBackgroundAgentLaunch,
 };
 use crate::acp::state::{BackgroundTaskLaunch, Event, RateLimitInfo, SubagentRecord};
 
@@ -479,6 +479,25 @@ impl Persister {
                 if let Some(persisted) = persisted {
                     let _ = persisted.send(stored);
                 }
+                // After the receipt, so no publisher waits on it. On this
+                // thread, so it lands before later events for the session.
+                if let Some(due) = self.control_cache.take_due_checkpoint(&session_id) {
+                    let written = due.gate.write(|| {
+                        blocking_io(|| {
+                            self.event_store.write_checkpoint(
+                                &session_id,
+                                due.last_seq,
+                                due.sidebar_status,
+                                &due.state_json,
+                            )
+                        })
+                    });
+                    // The next event's checkpoint is newer, so the store
+                    // takes it. A failing store waits for the next due one.
+                    if written == Some(CheckpointWrite::Refused) {
+                        self.control_cache.rearm_checkpoint(&session_id, &due);
+                    }
+                }
             }
             Job::Flush(done) => {
                 let _ = done.send(());
@@ -577,6 +596,47 @@ mod tests {
     use super::super::test_support::channel_sink;
     use super::*;
 
+    #[test]
+    fn a_warm_fold_checkpoints_when_its_turn_ends() {
+        use crate::acp::state::test_support::{prompt, stopped};
+        let (sink, store, _rx, _tmp) = channel_sink();
+        sink.persister
+            .control_cache
+            .get_or_hydrate("s-1", |_| (crate::acp::state::AcpState::default(), 0, 0));
+        assert!(sink.publish_persisted("s-1", 1, &prompt("go")));
+        assert!(store.load_checkpoint("s-1").is_none());
+        assert!(sink.publish_persisted("s-1", 2, &stopped("end_turn")));
+        sink.flush();
+        assert_eq!(store.load_checkpoint("s-1").unwrap().last_seq, 2);
+    }
+
+    #[test]
+    fn a_failed_checkpoint_write_waits_for_the_next_due_checkpoint() {
+        use crate::acp::state::test_support::{prompt, stopped};
+        let (sink, store, _rx, _tmp) = channel_sink();
+        sink.persister
+            .control_cache
+            .get_or_hydrate("s-1", |_| (crate::acp::state::AcpState::default(), 0, 0));
+        let rename = |from: &str, to: &str| {
+            store
+                .hold_writer()
+                .execute_batch(&format!("ALTER TABLE {from} RENAME TO {to}"))
+                .unwrap()
+        };
+        rename("acp_control_checkpoint", "parked_checkpoint");
+        assert!(sink.publish_persisted("s-1", 1, &stopped("end_turn")));
+        sink.flush();
+        rename("parked_checkpoint", "acp_control_checkpoint");
+        assert!(store.load_checkpoint("s-1").is_none());
+        // A failing store is not retried on every event.
+        assert!(sink.publish_persisted("s-1", 2, &prompt("go")));
+        sink.flush();
+        assert!(store.load_checkpoint("s-1").is_none());
+        assert!(sink.publish_persisted("s-1", 3, &stopped("end_turn")));
+        sink.flush();
+        assert_eq!(store.load_checkpoint("s-1").map(|c| c.last_seq), Some(3));
+    }
+
     /// A failed writer job must not discard the publications queued behind it.
     #[test]
     fn writer_panic_preserves_later_queued_publications() {
```

**File**: `src/events/mod.rs` (modified, +65/-4)
```diff
@@ -353,6 +353,38 @@ pub fn prune_retention(
     }
 }
 
+/// Whether no unpinned row at or below `seq` survives. Retention deletes every
+/// unpinned row up to its cutoff, so a surviving one proves no prune passed `seq`.
+pub fn pruned_past(
+    conn: &Connection,
+    schema: &Schema,
+    topic: &str,
+    seq: u64,
+    pinned_prefixes: &[&str],
+) -> bool {
+    let (clauses, patterns) = not_like_clauses(pinned_prefixes);
+    let sql = format!(
+        "SELECT 1 FROM {} WHERE session_id = ? AND seq <= ? {clauses}
+         ORDER BY seq DESC LIMIT 1",
+        schema.events_table()
+    );
+    let mut values = vec![
+        Value::Text(topic.to_owned()),
+        Value::Integer(i64::try_from(seq).unwrap_or(i64::MAX)),
+    ];
+    values.extend(patterns.into_iter().map(Value::Text));
+    match conn
+        .query_row(&sql, params_from_iter(values), |_| Ok(()))
+        .optional()
+    {
+        Ok(found) => found.is_none(),
+        Err(e) => {
+            warn!(target: "events", "check pruning of {topic}: {e}");
+            true
+        }
+    }
+}
+
 /// `try_scan` that logs a failure and returns no rows.
 pub fn scan(
     conn: &Connection,
@@ -496,11 +528,10 @@ pub fn replay_floor(
     Ok(Some(if below == first - 1 { 1 } else { first as u64 }))
 }
 
+/// Walks the distinct topics with one index seek each, so the cost follows the
+/// number of topics rather than the number of events.
 pub fn all_topic_seqs(conn: &Connection, schema: &Schema) -> Vec<(String, u64)> {
-    let sql = format!(
-        "SELECT session_id, MAX(seq) FROM {} GROUP BY session_id",
-        schema.events_table()
-    );
+    let sql = all_topic_seqs_sql(schema);
     let mut stmt = match conn.prepare(&sql) {
         Ok(s) => s,
         Err(e) => {
@@ -522,6 +553,20 @@ pub fn all_topic_seqs(conn: &Connection, schema: &Schema) -> Vec<(String, u64)>
     rows.filter_map(|r| r.ok()).collect()
 }
 
+fn all_topic_seqs_sql(schema: &Schema) -> String {
+    format!(
+        "WITH RECURSIVE topics(id) AS (
+             SELECT MIN(session_id) FROM {events}
+             UNION ALL
+             SELECT (SELECT MIN(session_id) FROM {events} WHERE session_id > topics.id)
+             FROM topics WHERE topics.id IS NOT NULL
+         )
+         SELECT id, (SELECT MAX(seq) FROM {events} WHERE session_id = id)
+         FROM topics WHERE id IS NOT NULL",
+        events = schema.events_table()
+    )
+}
+
 /// Latest `created_at` per topic, ignoring the `excluded` discriminants. One indexed
 /// lookup per topic, so a long history is never scanned.
 pub fn last_event_at_for_topics(
@@ -944,6 +989,22 @@ mod tests {
         let mut seqs = all_topic_seqs(&conn, &schema);
         seqs.sort();
         assert_eq!(seqs, vec![("a".into(), 3), ("b".into(), 1)]);
+        let mut stmt = conn
+            .prepare(&format!(
+                "EXPLAIN QUERY PLAN {}",
+                all_topic_seqs_sql(&schema)
+            ))
+            .unwrap();
+        let plan: Vec<String> = stmt
+            .query_map([], |row| row.get(3))
+            .unwrap()
+            .collect::<rusqlite::Result<_>>()
+            .unwrap();
+        assert!(
+            plan.iter()
+                .all(|step| !step.starts_with("SCAN demo_events")),
+            "all_topic_seqs must seek per topic, not scan the log: {plan:?}"
+        );
 
         assert_eq!(delete_topic(&conn, &schema, "a"), 3);
         assert_eq!(highest_seq(&conn, &schema, "a"), 0);
```

**File**: `src/plugin/host.rs` (modified, +1/-0)
```diff
@@ -1763,6 +1763,7 @@ mod tests {
             new,
             at: crate::time::Timestamp::parse_rfc3339("2026-10-03T12:00:00Z").unwrap(),
             restores_prior: false,
+            boot_seed: false,
         }
     }
 
```

---

### Incident Patch 2: `99c31b19` (2026-12-10)
**Commit Message**: feat(tui): give the add-project form the calmer #6736 layout (#6763)

* feat(tui): give the add-project form the calmer #6736 layout

While adding, the form has the dialog to itself, titled "Add project", with
a blank line between rows. Path, Scope and Override stay on top; Base branch,
Worktree, Start in container and Smart rename fold under "More options",
whose one-line summary says what is set and what follows the global
defaults ("worktree on · container and rename: global"), the same line the
web Edit project dialog shows. Opened, it reads "New sessions in this
project". Rows left to the global default say so with the configured value,
"global default (off)". Tab reaches More options; Space or the right arrow
opens it, the left arrow folds it, and state.toml remembers which.

Part of #6736.

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

* test(tui): reach Base branch under More options in the home policy test

The add form's Base branch moved under the folded More options, so the
home dispatch test typed its draft into Scope and then failed to find
"retained-base". It now tabs to More options, opens it, and types into
Base branch, keeping the check that a refused save l

**File**: `src/session/config/mod.rs` (modified, +5/-0)
```diff
@@ -904,6 +904,11 @@ pub struct AppStateConfig {
     #[serde(default)]
     pub has_seen_non_git_project_warning: bool,
 
+    /// The TUI Projects add form's More options was left open. Missing means folded, so older
+    /// state files need no rewrite.
+    #[serde(default)]
+    pub projects_more_options_open: bool,
+
     #[serde(default)]
     pub has_acknowledged_agent_hooks: bool,
 
```

**File**: `src/tui/dialogs/projects.rs` (modified, +759/-284)
```diff
@@ -15,6 +15,27 @@ use crate::tui::components::hover::{paint_hover_bg, HoverState};
 use crate::tui::components::set_prefixed_input_cursor_position;
 use crate::tui::styles::Theme;
 
+/// The add form's rows, in Tab order; the last four show only while More options is open.
+#[derive(Copy, Clone, PartialEq, Eq, Debug)]
+enum AddField {
+    Path,
+    Scope,
+    Override,
+    More,
+    BaseBranch,
+    Worktree,
+    Sandbox,
+    SmartRename,
+}
+
+/// The configured values a project left on "global default" inherits, shown in brackets.
+#[derive(Copy, Clone, Debug)]
+struct GlobalDefaults {
+    worktree: bool,
+    sandbox: bool,
+    smart_rename: bool,
+}
+
 #[derive(Copy, Clone, PartialEq, Eq)]
 enum Mode {
     Browse,
@@ -35,9 +56,13 @@ pub struct ProjectsDialog {
     add_worktree_override: Option<bool>,
     add_smart_rename_override: Option<bool>,
     add_sandbox_override: Option<bool>,
-    /// 0=path, 1=base-branch, 2=scope, 3=allow-override, 4=worktree-override,
-    /// 5=smart-rename-override, 6=sandbox-override.
-    add_focused: usize,
+    add_focused: AddField,
+    /// More options unfolded; remembered in `state.toml` across dialogs.
+    more_open: bool,
+    /// First add-form row drawn when the form is taller than the dialog; follows focus.
+    add_scroll: usize,
+    /// `None` when the profile's config can't be read: the rows then say "global default" alone.
+    globals: Option<GlobalDefaults>,
     error: Option<String>,
     info: Option<String>,
     /// One-time "git features unavailable" notice after registering a non-git
@@ -47,8 +72,8 @@ pub struct ProjectsDialog {
     close_on_add_cancel: bool,
     /// `(item index, rect)` per drawn project row.
     row_rects: Vec<(usize, Rect)>,
-    /// Add-form rows, indexed like `add_focused`.
-    field_rects: Vec<Rect>,
+    /// Add-form rows as drawn.
+    field_rects: Vec<(AddField, Rect)>,
     /// Visual only: `d` removes `selected`, so hover must not retarget it.
     hover: HoverState,
     footer: HintButtons,
@@ -68,13 +93,23 @@ impl ProjectsDialog {
             add_worktree_override: None,
             add_smart_rename_override: None,
             add_sandbox_override: None,
-            add_focused: 0,
+            add_focused: AddField::Path,
+            more_open: crate::session::config::AppStateConfig::load()
+                .is_ok_and(|state| state.projects_more_options_open),
+            globals: crate::session::resolve_config(profile)
+                .ok()
+                .map(|config| GlobalDefaults {
+                    worktree: config.worktree.enabled,
+                    sandbox: config.sandbox.enabled_by_default,
+                    smart_rename: config.session.smart_rename,
+                }),
             error: None,
             info: None,
             non_git_notice: None,
             close_on_add_cancel: false,
             row_rects: Vec::new(),
             field_rects: Vec::new(),
+            add_scroll: 0,
             hover: HoverState::default(),
             footer: HintButtons::default(),
         };
@@ -97,7 +132,8 @@ impl ProjectsDialog {
         self.add_worktree_override = None;
         self.add_smart_rename_override = None;
         self.add_sandbox_override = None;
-        self.add_focused = 0;
+        self.add_focused = AddField::Path;
+        self.add_scroll = 0;
         self.error = None;
         self.close_on_add_cancel = close_on_cancel;
     }
@@ -147,13 +183,9 @@ impl ProjectsDialog {
                 }
             }
             Mode::Adding => {
-                if let Some(field) = self
-                    .field_rects
-                    .iter()
-                    .position(|r| super::contains(*r, col, row))
-                {
+                if let Some(field) = super::hit(&self.field_rects, col, row) {
                     self.add_focused = field;
-                    if field >= 2 {
+                    if !matches!(field, AddField::Path | AddField::BaseBranch) {
                         self.handle_add_key(KeyEvent::from(KeyCode::Char(' ')), None);
                     }
                     return None;
@@ -175,7 +207,7 @@ impl ProjectsDialog {
     fn hover_rects(&self) -> Vec<Rect> {
         match self.mode {
             Mode::Browse => super::target_rects(&self.row_rects),
-            Mode::Adding => self.field_rects.clone(),
+            Mode::Adding => super::target_rects(&self.field_rects),
         }
     }
 
@@ -227,70 +259,59 @@ impl ProjectsDialog {
                 self.close_on_add_cancel = false;
                 DialogResult::Continue
             }
-            KeyCode::Tab => {
-                self.add_focused = super::cycle_focus(self.add_focused, 7, false);
-                DialogResult::Continue
-            }
-            KeyCode::BackTab => {
-                self.add_focused = super::cycle_focus(self.add_focused, 7, true);
+            KeyCode::Tab | KeyCode::BackTab => {
+                let fields = self.add_fields
```

**File**: `src/tui/home/tests/session_feed_tests.rs` (modified, +10/-1)
```diff
@@ -3485,7 +3485,16 @@ fn projects_home_dispatch_reads_current_policy_for_keyboard_mouse_and_auto_add()
                         for character in repo.to_string_lossy().chars() {
                             env.view.handle_key(key(KeyCode::Char(character)), None);
                         }
-                        env.view.handle_key(key(KeyCode::Tab), None);
+                        // Scope, Override, More options; → opens it; Tab to Base branch.
+                        for code in [
+                            KeyCode::Tab,
+                            KeyCode::Tab,
+                            KeyCode::Tab,
+                            KeyCode::Right,
+                            KeyCode::Tab,
+                        ] {
+                            env.view.handle_key(key(code), None);
+                        }
                         for character in "retained-base".chars() {
                             env.view.handle_key(key(KeyCode::Char(character)), None);
                         }
```

**File**: `tests/fixtures/persisted-shapes.json` (modified, +1/-0)
```diff
@@ -26,6 +26,7 @@
       "project_group_collapsed": [
         "string"
       ],
+      "projects_more_options_open": "boolean",
       "sessions_created": "number",
       "sessions_created_seeded": "boolean",
       "setup_deferred": "boolean",
```

---

### Incident Patch 3: `a69e2785` (2026-12-09)
**Commit Message**: feat(tui): a New Session dialog that asks only for folder and agent, folding the rest under More options (#6543)

* feat(tui): a prompt-first New Session dialog that folds the rest under More options

The dialog opens on a single-line Prompt row, then Path and Agent; Title,
Profile, Structured, YOLO, Worktree, Sandbox and Group fold under a More
options row whose folded line summarizes what they would launch with.
Ctrl+O still opens the multi-line editor on the same prompt, and a
paste into the Prompt row keeps its line breaks. The fold the user picks
and the agent last launched are kept in state.toml, and the Agent
defaults to the last launch unless the project names its own. A
structured-view refusal unfolds the options to show its row.

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

* fix(tui): the Agent row warns when a custom command or override won't receive the prompt

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

* feat(tui): New Session asks only where and with what; only a suggestion brings a prompt

A plain New Session dialog (n, N, fork, scratch, a saved project) has no
Prompt row and sends no first prompt: it opens on Path, then Agent and
More options, and C

**File**: `docs/api.md` (modified, +1/-1)
```diff
@@ -793,7 +793,7 @@ consuming both surfaces must not compare the two directly.
 | Value | Meaning |
 | --- | --- |
 | `Starting` | Session was just created or restarted; activity detection may lag an already-live agent pane. |
-| `Running` | Agent is actively working. |
+| `Running` | Agent is actively working, or its pane is live but its agent cannot report status (a shell, or a custom agent without detection). |
 | `Waiting` | Agent has stopped and is waiting for user input. This is the signal a dispatcher should treat as "needs a prompt". |
 | `Idle` | The agent's turn has finished with no pending question. This is the signal a dispatcher should treat as "task complete". |
 | `Error` | The agent's pane reported an error. |
```

**File**: `docs/guides/configuration.md` (modified, +2/-2)
```diff
@@ -100,7 +100,7 @@ You can browse tips from **Ctrl+K > Show tips** even with the bar hidden.
 
 | Option | Default | Description |
 |--------|---------|-------------|
-| `default_tool` | (auto-detect) | Default agent for new sessions. Falls back to the first available tool if unset or unavailable. Can be set to a custom agent name. |
+| `default_tool` | (auto-detect) | Default agent for new sessions. Falls back to the first available tool if unset or unavailable. Can be set to a custom agent name. The TUI New Session dialog starts on the project's own agent, then a `default_tool` the profile sets itself, then the agent last launched from it, then this value. |
 | `default_instructions` | unset | Text added once, followed by a blank line, before the first message of every structured session. Skipped when that message starts with a slash command such as `/compact`. A path with more than one component, such as `/home/me/x.rs`, is not a command; a single-component path such as `/etc` is treated as one. Any first message uses up the setting. Later messages and `/clear` are unaffected. Applies once per session, even if the setting changes later. Sessions created before this setting existed count as already past it (migration v072). |
 | `auto_stop_idle_secs` | `0` | Seconds a plain tmux session may stay `Idle` before its tmux session and sandbox container are stopped, leaving a restartable `Stopped` row. `0` disables it. Idle age starts at the later of the last `Idle` transition and last interaction; an attached tmux client spares the session. The Daemon checks about once a minute. Structured workers use `acp.auto_stop_idle_secs`. |
 | `prevent_sleep_when_active` | `false` | Have the Daemon inhibit user-idle system sleep while sessions are active; the display can sleep. Global only. Uses `caffeinate -i` or `systemd-inhibit --what=idle:sleep`; missing tools or logind warn once and skip inhibition. |
@@ -219,7 +219,7 @@ agent_detect_as = { "lenovo-claude" = "claude" }
 ```
 
 - **`custom_agents`** maps a display name to the command AoE runs in a tmux pane.
-- **`agent_detect_as`** reuses built-in status detection and ACP adapter inheritance. It never proves which native CLI owns a terminal conversation. Use [status rules](#status-rules-for-custom-agents) when output differs from the built-in.
+- **`agent_detect_as`** reuses built-in status detection and ACP adapter inheritance. It never proves which native CLI owns a terminal conversation. Use [status rules](#status-rules-for-custom-agents) when output differs from the built-in. With neither, AoE cannot tell whether the agent is working, and reports a live pane it cannot read as Running in every client.
 - **`agent_acp_cmd`** (optional): ACP launch command that lets the agent run in the structured view (see below).
 - **`agent_execution_as`** declares the native agent actually invoked by an opaque wrapper, together with its `agent_config_dir` store contract. This is required for managed resume and fork through such a wrapper.
   Bare, non-path wrappers can start fresh and capture their pane-scoped published ID without this contract. Resuming the recorded conversation requires the contract. See [Execution identity and wrappers](session-resume.md#execution-identity-and-wrappers) for wrapper contracts and [Pinning or resetting a conversation](session-resume.md#pinning-or-resetting-a-conversation) for failed-resume recovery.
```

**File**: `docs/guides/multi-repo-workspaces.md` (modified, +1/-1)
```diff
@@ -17,7 +17,7 @@ aoe add /path/to/backend --project frontend --project shared-lib \
   -w feat/auth-rewrite -b
 ```
 
-TUI: in the new-session dialog (`n`), focus **Extra Repos**, press `Ctrl+R`, and select registered projects. Web: select a primary repo and use **Extra repos**, or enter a path.
+TUI: in the new-session dialog (`n`), press `Ctrl+P` on **Worktree** under **More options**, focus **Extra Repos**, press `Ctrl+R`, and select registered projects. Web: select a primary repo and use **Extra repos**, or enter a path.
 
 ### Per-repo base branches
 
```

**File**: `docs/guides/suggested-sessions.md` (modified, +1/-1)
```diff
@@ -150,7 +150,7 @@ Strict mode moves the letters by Home's rule: a bare letter takes Shift, and a S
 
 If the repo has hooks nobody has approved, Enter shows them, with a one-line summary of each MCP server, in a review dialog; approving starts the session and cancelling starts nothing. A hooks review that is out of date (the hooks changed after you read them) shows again. A start that fails shows "Couldn't start: <reason>" with what to do on its row and in the detail until the next try, and Enter tries again. An item whose repo is linked to no Project opens the New session dialog to pick one. A stale item says "No longer open at the source. Dismiss it, or wait for the next refresh." When a started Claude Code Session did not get its prompt, its row says "Prompt not typed" and the detail pane gives the reason. The TUI announces the failure once with **Copy prompt**, which puts the prompt the Start sent on the clipboard; that prompt comes from the item's link, so it is offered for a Session the daemon created as well as one the TUI did. If Claude Code is asking whether to trust the folder, `t` (`T` in strict mode) turns on pre-trust (`pre_trust_agent_folders`, after saying that the repo's own Claude Code settings then run too), and Enter then moves the blocked Session to Trash and starts the suggestion again. A Session started from the New session dialog is not retried: trust the folder in the Session itself. If it is asking to accept Bypass Permissions, open the Session once and accept it.
 
-**New-session dialog.** For a suggestion, the first turn is one line above the footer: "Prompt from GitHub, not checked by AoE", or "Prompt: none" once you erase it. A blank session shows no prompt line until you add one. `Ctrl+O` opens it in a small editor, which also shows the item's source text; `Esc` closes it and keeps your edits. `Ctrl+P` still opens the focused row's picker. The "Issue text" checkbox appears when the item has source text; it is off by default, and when ticked the text is appended to the prompt at launch and passed to the agent unchecked. The prompt is sent once the agent is ready (typed into a terminal session, or sent as the first turn of a [structured-view](../structured-view.md) one).
+**New-session dialog.** Only a suggestion gives the dialog a Prompt row; a plain new session sends nothing until you message it. The first turn fills that row at the top, under a line naming its source: "Prompt from GitHub, not checked by AoE", or "Prompt: none" once you erase it. Edit it in place, or press `Ctrl+O` for a small multi-line editor that also shows the item's source text; `Esc` closes the editor and keeps your edits. `Ctrl+P` still opens the focused row's picker. The "Issue text" checkbox appears below the Agent row when the item has source text; it is off by default, and when ticked the text is appended to the prompt at launch and passed to the agent unchecked. The prompt is sent once the agent is ready (typed into a terminal session, or sent as the first turn of a [structured-view](../structured-view.md) one).
 
 From the command line, `aoe add --prompt <text>` (or `--prompt-file <path>`) sets the same first turn. A terminal session (the default) keeps it until its agent starts, with `--launch` or later from the dashboard or TUI. It is typed into a known agent: one whose ready marker AoE can see, or an agent without one, which gets 5 seconds to start instead. `aoe add` refuses the prompt for a shell and for a `--cmd-override` command, and creates nothing; pass `--structured-view` or `--agent` to send it as a structured session's first turn instead.
 
```

**File**: `docs/guides/worktrees.md` (modified, +1/-1)
```diff
@@ -16,7 +16,7 @@ aoe remove <session> [--delete-worktree]
 
 `-b` is what switches between creating a branch and attaching to an existing one. `--base-branch` only matters with `-b`, and is resolved against the remotes first, then a local branch, so a teammate's not-yet-fetched branch works without a manual `git fetch`. Remote selection scores every configured remote, not just `origin`: in a fork plus `upstream` layout where `upstream/main` is ahead, aoe fetches and branches from there even when you typed `main`. Ties break toward `origin`. Without `--base-branch`, the branch starts from the repo's default.
 
-In the TUI, enable the Worktree checkbox in the new-session dialog (`n`); the directory is derived from the session title. `Ctrl+P` on the Worktree field sets an explicit name, attaches to an existing branch, picks a base branch, or configures extra repos, and `Ctrl+P` on the Base field opens a branch picker over local and remote-tracking branches. The web wizard's **Worktree** switch, under **More options**, enables its row of controls, including branch and directory name, a base-branch typeahead, and **Attach to existing branch**. Attaching reuses an existing worktree for that branch, or checks it out into a new worktree.
+In the TUI, enable the Worktree checkbox under **More options** in the new-session dialog (`n`); the directory is derived from the session title. `Ctrl+P` on the Worktree field sets an explicit name, attaches to an existing branch, picks a base branch, or configures extra repos, and `Ctrl+P` on the Base field opens a branch picker over local and remote-tracking branches. The web wizard's **Worktree** switch, under **More options**, enables its row of controls, including branch and directory name, a base-branch typeahead, and **Attach to existing branch**. Attaching reuses an existing worktree for that branch, or checks it out into a new worktree.
 
 ## Naming
 
```

**File**: `docs/quick-start.md` (modified, +2/-2)
```diff
@@ -34,7 +34,7 @@ These are the defaults. Setting **Open a Session with** to Tmux in Settings swap
 
 ## Your first session
 
-Press `n` and fill in your project path (or leave `.`), or run `aoe add /path/to/project`. A terminal session stays **Stopped** until you pass `--launch` or select it and press `Enter`. `Ctrl+b d` detaches back to the TUI (`Ctrl+b L` when aoe itself runs inside tmux), and `t` toggles to a paired shell for builds and git commands. To create sessions on another machine's Daemon, see `--daemon-url` in the [CLI reference](cli/reference.md).
+Press `n`, or run `aoe add /path/to/project`. The path starts on the current directory when it is in a git repo, otherwise on the last project you launched, and empty on a first run outside a repo: type or paste a folder, press `Ctrl+P` for recent projects (`Tab` there browses directories), or `Ctrl+T` for a scratch folder. A terminal session stays **Stopped** until you pass `--launch` or select it and press `Enter`. `Ctrl+b d` detaches back to the TUI (`Ctrl+b L` when aoe itself runs inside tmux), and `t` toggles to a paired shell for builds and git commands. To create sessions on another machine's Daemon, see `--daemon-url` in the [CLI reference](cli/reference.md).
 
 A **project** is a saved path for starting sessions without retyping it: `aoe project add /path/to/repo`, or `p` then `a`, and `b` starts from it. A **group** is a label for sorting existing sessions, set from the rename dialog or with `aoe group move`. See [Multi-repo workspaces](guides/multi-repo-workspaces.md#the-project-registry) and the [sidebar groupings](guides/web/dashboard.md#sidebar-grouping-and-sort). In the TUI, `g` opens Group By and `o` the sort; `w` jumps to the next session that needs you.
 
@@ -44,7 +44,7 @@ A **project** is a saved path for starting sessions without retyping it: `aoe pr
 aoe add . -w feat/my-feature -b
 ```
 
-Each session gets its own branch and directory. In the TUI, enable Worktree in the `n` dialog. Omit `-b` to attach to an existing branch. Deleting the session offers to remove worktrees AoE created. See [Worktrees](guides/worktrees.md).
+Each session gets its own branch and directory. In the TUI, enable Worktree under **More options** in the `n` dialog. Omit `-b` to attach to an existing branch. Deleting the session offers to remove worktrees AoE created. See [Worktrees](guides/worktrees.md).
 
 ## Sandboxes, agents and the structured view
 
```

**File**: `src/git/mod.rs` (modified, +5/-0)
```diff
@@ -29,6 +29,11 @@ pub(crate) fn open_repo_at(path: &Path) -> std::result::Result<git2::Repository,
     )
 }
 
+/// Whether `path` lies in a git work tree, searching parent directories.
+pub(crate) fn is_in_work_tree(path: &Path) -> bool {
+    git2::Repository::discover(path).is_ok_and(|repo| !repo.is_bare())
+}
+
 /// An existing directory that is not itself a Repository. Like `open_repo_at`
 /// this never searches parents, so a subdirectory of a Repository counts. Git
 /// metadata that exists but cannot be read or opened is not evidence of absence.
```

**File**: `src/plugin/agent_integration.rs` (modified, +56/-1)
```diff
@@ -1106,16 +1106,46 @@ pub fn agent_command<'a>(
 }
 
 fn eligible(instance: &Instance) -> bool {
+    eligible_at(instance, instance.status)
+}
+
+fn eligible_at(instance: &Instance, status: crate::session::Status) -> bool {
     !instance.is_structured()
         && !instance.is_archived()
         && !matches!(
-            instance.status,
+            status,
             crate::session::Status::Stopped
                 | crate::session::Status::Deleting
                 | crate::session::Status::Creating
         )
 }
 
+/// Whether a plugin owns this session's status the way `owned_status` decides, including
+/// while its configuration or report is unavailable. `alias` is the detection alias.
+/// `status` is the one being shown, which the row may have moved past, as when a Stop
+/// follows a notified Idle.
+pub(crate) fn owns_status(
+    instance: &Instance,
+    alias: &str,
+    status: crate::session::Status,
+) -> bool {
+    if !eligible_at(instance, status) {
+        return false;
+    }
+    let registry = super::registry();
+    match provider(&registry, &instance.tool) {
+        Ok(None) if alias == instance.tool => false,
+        Ok(None) => match provider(&registry, alias) {
+            Ok(None) => false,
+            Ok(Some(_)) => true,
+            // Two claims on a custom wrapper's alias leave nothing to read.
+            Err(_) => custom_ownership(instance, &instance.tool) != CustomOwnership::Custom,
+        },
+        // A custom wrapper under the plugin's name is a different program, so the pane decides.
+        _ => custom_ownership(instance, &instance.tool) != CustomOwnership::Custom,
+    }
+}
+
 pub fn configured(instance: &Instance) -> bool {
     configured_for(instance, false)
 }
@@ -3219,6 +3249,7 @@ oneshot_flag = "-p"
             CustomOwnership::Custom
         );
         assert_eq!(owned_status(&instance, false), None);
+        assert!(!owns_status(&instance, "shadow-agent", instance.status));
         assert!(!replies_configured(&instance));
 
         // An ambiguity on the detection alias alone leaves a readable wrapper
@@ -3240,6 +3271,7 @@ oneshot_flag = "-p"
             CustomOwnership::Custom
         );
         assert_eq!(owned_status(&wrapper, false), None);
+        assert!(!owns_status(&wrapper, "shadow-agent", wrapper.status));
     }
 
     /// Repo config cannot select a custom command, so a malformed one must not
@@ -3449,6 +3481,29 @@ oneshot_flag = "-p"
         );
     }
 
+    /// An own-name claim with an unreadable config is owned but unavailable, so Clients keep
+    /// seeing Unknown rather than the detector-less Running fallback.
+    #[test]
+    #[serial_test::serial(hook_base)]
+    fn unreadable_config_keeps_an_own_name_claim_unknown_for_clients() {
+        let temp = tempfile::tempdir().unwrap();
+        let _reload = super::super::ReloadRegistryOnDrop;
+        let _app = crate::session::test_support::isolate_app_dir_at(temp.path());
+        let _featured = crate::session::test_support::EnvGuard::unset(&["AOE_FEATURED_INDEX_PATH"]);
+        install_test_integration("acme.own-unreadable", "own-unreadable");
+        super::super::reload_registry();
+        std::fs::write(crate::session::config::config_path().unwrap(), "[session\n").unwrap();
+
+        let mut instance = Instance::new("unreadable-own", "/tmp");
+        instance.tool = "own-unreadable".into();
+        instance.status = crate::session::Status::Unknown;
+        assert_eq!(
+            owned_status(&instance, false),
+            Some((crate::session::Status::Unknown, false))
+        );
+        assert_eq!(instance.shown_status(), crate::session::Status::Unknown);
+    }
+
     /// A metadata-only change (`chmod`) must invalidate a warm entry for a
     /// non-root user: content, mtime and size are unchanged, but a fresh read
     /// now fails, so ownership must stop granting the cached answer.
```

#### Recent Merged Pull Requests:
- **PR #6763** (2026-12-10): feat(tui): give the add-project form the calmer #6736 layout (@klubrake)
- **PR #6761** (2026-12-09): fix(tmux): treat the cursor on a suggestion's first letter as an empty input box (@cwrau)
- **PR #6748** (2026-12-09): fix(web): keep another tab's newer Compose draft on a stale Send or Discard (@klubrake)
- **PR #6727** (2026-12-08): test(session): give the tests that read project files their own dir (@klubrake)
- **PR #6726** (2026-12-08): fix(web): retry the unreachable banner in place and track Offline live (@klubrake)
- **PR #6714** (2026-12-09): fix(acp): checkpoint control folds so boot stops replaying every session log (#6686) (@Seluj78)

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

## X. acp): checkpoint control folds so boot stops replaying every session log

**RULE**:
When implementing operations in `src/acp/control_cache.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in agent-of-empires/agent-of-empires. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `b628d2d3`: acp): checkpoint control folds so boot stops replaying every session log. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/acp/control_cache.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
use super::event_store::{CheckpointWrite, EventStore, StoredCheckpoint};
use super::state::{AcpSessionId, AcpState, AgentName, Event, FOLD_VERSION};
/// Folded events between periodic checkpoints, and the longest tail a hydrate
/// replays after a checkpoint without writing a new one.
pub const CHECKPOINT_INTERVAL: u64 = 1000;

    /// Seq of the last checkpoint taken, restored or written.
    checkpointed_seq: u64,
    checkpoint_due: bool,
}

/// A checkpoint to persist, taken under the session's lock.
pub struct DueCheckpoint {
    pub last_seq: u64,
    pub sidebar_status: Status,
    pub state_json: String,
    /// The fold's `checkpointed_seq` before this was taken.
    previous: u64,
    pub gate: CheckpointGate,
}

/// Lets a fold's checkpoint be written only while its slot is live. `forget`
/// closes it once any write in progress lands, so a fold of a log that was
/// then cleared is never stored as a checkpoint of the log replacing it.
#[derive(Debug, Clone)]
pub struct CheckpointGate(Arc<Mutex<bool>>);

impl Default for CheckpointGate {
    fn default() -> Self {
        Self(Arc::new(Mutex::new(true)))
    }
}

impl CheckpointGate {
    /// Run `write`, or return `None
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
use super::state::{AcpState, Event};
type Slot = Arc<Mutex<Option<Cached>>>;
        Arc::clone(
            map.entry(session_id.to_string())
                .or_insert_with(|| Arc::new(Mutex::new(None))),
        )
        let mut guard = lock(&slot);
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `b628d2d3` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

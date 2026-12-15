# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: agent-of-empires-agent-of-empires-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "agent-of-empires-agent-of-empires-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-15T22:42:27.148Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-agent-of-empires-agent-of-empires-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [agent-of-empires-agent-of-empires-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-15T22:42:27.148Z`  
> **Learning ID**: `LEARN-EVO-agent-of-empires-agent-of-empires-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), L (Deployment & Operations Intelligence), B (Product Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 64%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from agent-of-empires-agent-of-empires-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/agent-of-empires-agent-of-empires-learnings.md`  
> **Source**: github ([https://github.com/agent-of-empires/agent-of-empires](https://github.com/agent-of-empires/agent-of-empires))  
> **Source Version**: `ab064269`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-15T22:41:41.701Z  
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
> **Harvest Timestamp**: 2026-12-15T22:41:41.561Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `agent-of-empires/agent-of-empires`
- **Description**: Manage multiple Claude Code, OpenCode agents from either TUI or Web for easy access on mobile. Also supports Mistral Vibe, Codex CLI, Gemini CLI, Pi.dev, Copilot CLI, Factory Droid Coding.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 5504 stars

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
import {
  streamText,
  tool,
  stepCountIs,
  type ModelMessage,
  type FinishReason,
  type StoppedBy,
} from "ai";
import { z } from "zod";
import { appendTurn, createTranscript, loadTranscript } from "./transcript.ts";
import { toolCallMeta } from "./aoeMeta.ts";
import { classifyKind } from "./toolKind.ts";
import { createAgentStream } from "./transport.ts";
import { DEFAULT_MODEL, pickModel } from "./model.ts";
import { shellInvocation } from "./shell.ts";
import { budgetExhausted, cutoffNotice, maxSteps } from "./stepBudget.ts";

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
    const stepBudget = maxSteps();
    const result = streamText({
      model,
      messages: session.messages,
      tools,
      // Model steps allowed in one user turn, so the agent can compose
      // many Read/Write/Bash rounds before returning. Set with
      // AOE_AGENT_MAX_STEPS; see stepBudget.ts.
      stopWhen: stepCountIs(stepBudget),
      abortSignal,
    });

    const update = (update: Record<string, unknown>) =>
      client.notify("session/update", { sessionId: params.sessionId, update });

    let assistantBuffer = "";
    let finishReason: FinishReason | undefined;
    let stoppedBy: StoppedBy | undefined;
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
        case "finish": {
          finishReason = part.finishReason;
          stoppedBy = part.stoppedBy;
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
    // A budget stop after tool work means the model never answered, whether
    // or not it streamed a preamble first. Say so instead of reporting a
    // normal end, so the client can tell the user the turn was cut off
    // (#6772).
    if (budgetExhausted(finishReason, stoppedBy)) {
      await update({
        sessionUpdate: "agent_message_chunk",
        content: { type: "text", text: cutoffNotice(stepBudget) },
      }).catch(() => undefined);
      return { stopReason: "max_turn_requests" };
    }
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
  sessions.set(se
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

### Core Architecture Module: `acp-worker/aoe-agent/src/stepBudget.ts`
```
/**
 * Per-turn step budget for the `streamText` tool loop.
 *
 * `AOE_AGENT_MAX_STEPS` sets how many model steps one user turn may take
 * before the loop stops. The default is 64: at the old hardcoded 16, a turn
 * that needed more than about 31 tool calls ended right after a tool result,
 * with no assistant reply (#6772).
 *
 * Its own module so it is testable: `index.ts` calls `main()` at module
 * scope.
 */

import type { FinishReason, StoppedBy } from "ai";

/** Step budget used when `AOE_AGENT_MAX_STEPS` is unset or invalid. */
export const DEFAULT_MAX_STEPS = 64;

/** The environment variable that sets the per-turn step budget. */
export const MAX_STEPS_ENV = "AOE_AGENT_MAX_STEPS";

type Env = Record<string, string | undefined>;

/**
 * The step budget from `AOE_AGENT_MAX_STEPS`: a positive integer, or the
 * default when the variable is unset or blank. An invalid value also gets
 * the default, reported through `onInvalid` so a typo does not silently
 * shrink or grow the budget.
 */
export function maxSteps(
  env: Env = process.env,
  onInvalid: (value: string) => void = (value) =>
    process.stderr.write(
      `[aoe-agent] ${MAX_STEPS_ENV}=${JSON.stringify(value)} is not a positive integer; using ${DEFAULT_MAX_STEPS}\n`,
    ),
): number {
  const raw = env[MAX_STEPS_ENV]?.trim();
  if (!raw) return DEFAULT_MAX_STEPS;
  const parsed = /^\d+$/.test(raw) ? Number(raw) : NaN;
  if (!Number.isSafeInteger(parsed) || parsed < 1) {
    onInvalid(raw);
    return DEFAULT_MAX_STEPS;
  }
  return parsed;
}

/**
 * Notice appended to a turn the step budget cut off. It reads as a closing
 * remark, so it fits a turn that streamed no text and one that streamed a
 * preamble before its last tool call.
 */
export function cutoffNotice(stepBudget: number): string {
  return `\n[aoe-agent] stopped after ${stepBudget} steps; the turn was cut off before a final reply. Set ${MAX_STEPS_ENV} to a larger value to allow more steps.\n`;
}

/**
 * Whether a turn ended because the step budget ran out mid-work: the last
 * model call asked for more tool calls (`tool-calls`), and a `stopWhen`
 * condition, not the model, ended the loop. A turn that reaches the same
 * count and finishes on its own is not cut off.
 */
export function budgetExhausted(
  finishReason: FinishReason | undefined,
  stoppedBy: StoppedBy | undefined,
): boolean {
  return finishReason === "tool-calls" && stoppedBy === "stop-condition";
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
use crate::acp::acp_client::session_identity::{ordered_session_request, SessionRequestError};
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
 
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #7021** (2026-12-15): **Flaky test: acp::supervisor::launch::tests::a_worker_handle_names_the_container_of_an_enabled_sandbox**
  *Symptoms*: Test health scan, last 72h (2026-12-12 to 2026-12-15). The test failed in 3 runs across 3 different PRs or queue entries, with no change to the test itself in between. Looks intermittent or broken on current main-based branches; not an infra interruption.  Failing runs: - https://github.com/agent-of-empires/agent-of-empires/actions/runs/49406851548 (PR #6998) - https://github.com/agent-of-empires/agent-of-empires/actions/runs/49417913071 (PR #7012) - https://github.com/agent-of-empires/agent-of-empires/actions/runs/49422879614 (merge_group, PR #6936)  Related recent change to the area: #6987 touched src/acp/supervisor/launch.rs, worth checking first. A fix should follow plugins/agent-of-empires/aoe-maintainer/rules/deflake.md (stress repro before and after; no retries, skips or sleeps).

- **Issue #7008** (2026-12-15): **Daemon runtime read reports an idle Grok session as running**
  *Symptoms*: `aoe session show` and `aoe status`, both served by the Daemon, say `running` for 15+ minutes after a Grok turn ends. The Daemon's own log records the change to Idle, and the CLI's local `session capture --json` and `session wait --until idle` see idle. Grok status comes from plugin hooks (agent-of-empires.grok 0.1.0); Claude sessions are unaffected, so the served status likely misses hook-driven Idle for plugin agents. Seen on main 974c4caf. Possibly related: #6209 (hook-aware `skip_capture`), #6294.  Repro: start a Grok session, send a prompt, `aoe session wait <id> --until idle`, then compare `aoe session show <id> --json` with `aoe session capture <id> --json`.  _Note: this issue was drafted by Claude Opus 5.5 via back-and-forth with @njbrake. The reasoning and decisions are his; the prose is Claude's._ 
  **Post-Mortem & Fix Analysis**:
  > <!-- coderabbit-ai-generated:v1 -->  <!-- This is an auto-generated issue plan by CodeRabbit --> <details> <summary>🔗 Related PRs</summary> <dl> <dd> <br>  agent-of-empires/agent-of-empires#4886 - fix(cli): require daemon-backed runtime reads [merged] agent-of-empires/agent-of-empires#6209 - perf(daemon): stop re-forking and re-parsing on idle status ticks (`#5788`) [merged] </dd> </dl> </details>  --- <details> <summary>📝 Issue Planner</summary> <dl> <dd> <br>  <sub>Check the box below or use the `@coderabbitai plan` command to generate an implementation plan and prompts that you can use with your favorite coding assistant.</sub>  - [ ] <!-- {"checkboxId":"8d4f2b9c-3e1a-4f7c-a9b2-d5e8f1c4a7b9"} --> Create Plan </dd> </dl> </details>   --- <details> <summary> 🧪 Issue enrichment is currently in open beta.</summary> <dl> <dd> <br>   You can configure auto-planning by selecting labels in the issue_enrichment configuration.  To disable automatic issue enrichment, add the following to yo
  > @njbrake I'd like to take this one. From reading the code, the Daemon's row does go Idle, and the served read turns it back into `running`. `Instance::shown_status` shows Idle as Running when it thinks the agent can't report its own status, and that check doesn't count Agent hooks a plugin declares. Grok has no built-in entry, no pane rules and no `session.integration`, so it falls through. Claude is built in, so it's exempt. That makes it a core gap for any plugin agent whose status comes only from its hooks, not something specific to Grok. MCP `wait` and status hooks read the same value, so they're likely affected too. My plan is to count an active plugin declaration whose hooks carry a status as detection. I'll start with a unit test on the served row that fails on today's behaviour. 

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

### Incident Patch 1: `7283c0eb` (2026-12-15)
**Commit Message**: fix(session): preserve runtimes on indeterminate probes (#5058)

* fix(session): preserve runtimes on indeterminate probes

Refs #5052, #5054

* fix(session): preserve launch observation ownership

Keep immutable execution and OMP capture proof through finalization.
Refuse readiness and cleanup without owned, exclusive tmux identity.
Classify finite launch refusal without waiting for a response body.

Refs #5054, #5058

* test(session): reproduce indeterminate terminal creation finalization

* test(session): fence indeterminate creation release against peer updates

* test(recovery): reproduce validated readiness and custody findings

* test(recovery): qualify the creation status fixture

* fix(recovery): preserve custody and settle known launch refusals

* fix(recovery): type the non-destructive handoff result

* fix(recovery): retain existing revival scope policy

* test(recovery): persist the retained canonical poller observation

* fix(recovery): restore the confirmed OMP capture CAS baseline

* test(recovery): reproduce direct-start reservation leak after refusal

* fix(recovery): release only the refused direct-start launch reservation

* fix(recovery): preserve reload captur

**File**: `aoe-daemon-client/src/error.rs` (modified, +17/-0)
```diff
@@ -35,6 +35,7 @@ pub enum ApiErrorCode {
     ProtocolMismatch,
     RuntimeEpochMismatch,
     ResumeFailed,
+    LaunchIndeterminate,
     ManagedResumeRefused(ManagedResumeCause),
     StartFailed,
     SandboxMigrationDeferred,
@@ -150,6 +151,7 @@ impl ApiErrorCode {
             Self::ProtocolMismatch => "protocol_mismatch",
             Self::RuntimeEpochMismatch => "runtime_epoch_mismatch",
             Self::ResumeFailed => "resume_failed",
+            Self::LaunchIndeterminate => "launch_indeterminate",
             Self::ManagedResumeRefused(_) => "managed_resume_refused",
             Self::NoRevive => "no_revive",
             Self::CreationTrustChanged => "creation_trust_changed",
@@ -237,6 +239,7 @@ impl ApiErrorCode {
             | Self::RuntimeEpochMismatch
             | Self::PinNamespaceBusy
             | Self::ResumeFailed
+            | Self::LaunchIndeterminate
             | Self::ManagedResumeRefused(_)
             | Self::SandboxMigrationDeferred
             | Self::PurgeFailed
@@ -372,6 +375,7 @@ impl ApiErrorCode {
             b"outcome_unconfirmed" => Self::OutcomeUnconfirmed,
             b"agent_hooks_not_approved" => Self::AgentHooksNotApproved,
             b"resume_failed" => Self::ResumeFailed,
+            b"launch_indeterminate" => Self::LaunchIndeterminate,
             b"managed_resume_refused" => Self::ManagedResumeRefused(managed_resume_cause(headers)),
             b"no_revive" => Self::NoRevive,
             b"creation_trust_changed" => Self::CreationTrustChanged,
@@ -753,6 +757,18 @@ mod tests {
                 Some(ApiErrorCode::DiffBaseSuperseded),
             ),
             (StatusCode::FORBIDDEN, "session_archived", false, None),
+            (
+                StatusCode::CONFLICT,
+                "launch_indeterminate",
+                false,
+                Some(ApiErrorCode::LaunchIndeterminate),
+            ),
+            (
+                StatusCode::INTERNAL_SERVER_ERROR,
+                "launch_indeterminate",
+                false,
+                None,
+            ),
             (
                 StatusCode::CONFLICT,
                 "managed_resume_refused",
@@ -1155,6 +1171,7 @@ mod tests {
             RuntimeEpochMismatch,
             ResumeFailed,
             ManagedResumeRefused(ManagedResumeCause::ExecutionContextUnattested),
+            LaunchIndeterminate,
             NoRevive,
             CreationTrustChanged,
             CreationCancelled,
```

**File**: `aoe-daemon-client/src/lib.rs` (modified, +7/-0)
```diff
@@ -142,6 +142,9 @@ fn committed_failure_message(code: ApiErrorCode) -> &'static str {
     }
     match code {
         ApiErrorCode::ManagedResumeRefused(cause) => cause.message(),
+        ApiErrorCode::LaunchIndeterminate => {
+            "Launch committed but readiness is unconfirmed; runtime preserved"
+        }
         ApiErrorCode::PurgeFailed => "Purge failed; apply its committed state before retrying",
         ApiErrorCode::ResumeFailed => {
             "Resume failed after start committed; the conversation is preserved for explicit retry"
@@ -173,6 +176,8 @@ fn daemon_status_message(status: StatusCode, code: Option<ApiErrorCode>, body: &
         Some(ApiErrorCode::ManagedResumeRefused(cause)) => cause.message().into(),
         Some(ApiErrorCode::AgentHooksNotApproved) =>
             "Agent hook paths have not been approved; run `aoe hooks approve` on the Daemon host before launching".into(),
+        Some(ApiErrorCode::LaunchIndeterminate) =>
+            "Launch or readiness could not be verified. Check canonical state before retrying.".into(),
         Some(ApiErrorCode::SmartRenameSkipped) => {
             "Auto-name is unavailable for this session; check its repository and tool configuration"
                 .into()
@@ -1252,6 +1257,7 @@ impl DaemonClient {
                         | ApiErrorCode::SandboxMigrationDeferred
                         | ApiErrorCode::SandboxMigrationFailed
                         | ApiErrorCode::ResumeFailed
+                        | ApiErrorCode::LaunchIndeterminate
                         | ApiErrorCode::ManagedResumeRefused(_)
                         | ApiErrorCode::PurgeFailed
                 )
@@ -1282,6 +1288,7 @@ impl DaemonClient {
                         | ApiErrorCode::TrashIncomplete
                         | ApiErrorCode::LifecycleSuperseded
                         | ApiErrorCode::ManagedResumeRefused(_)
+                        | ApiErrorCode::LaunchIndeterminate
                         | ApiErrorCode::SandboxMigrationDeferred
                         | ApiErrorCode::SandboxMigrationFailed
                 )
```

**File**: `aoe-daemon-client/src/tests.rs` (modified, +101/-0)
```diff
@@ -755,6 +755,65 @@ async fn restart_request_encodes_the_session_id_as_one_path_segment() {
     let captured = next_request(rx).await;
     assert_eq!(captured.path, "/api/sessions/sess%2Fa%3Fb/restart");
 }
+
+#[tokio::test]
+async fn launch_indeterminate_does_not_wait_for_anonymous_response_body() {
+    use tokio::io::{AsyncReadExt, AsyncWriteExt};
+
+    let listener = tokio::net::TcpListener::bind("127.0.0.1:0").await.unwrap();
+    let client =
+        DaemonClient::new(&format!("http://{}", listener.local_addr().unwrap()), None).unwrap();
+    let (headers_sent, headers_seen) = tokio::sync::oneshot::channel();
+    let (release_body, body_released) = tokio::sync::oneshot::channel();
+    let server = tokio::spawn(async move {
+        let (mut socket, _) = listener.accept().await.unwrap();
+        let mut request = Vec::new();
+        while !request.ends_with(b"\r\n\r\n") {
+            request.push(socket.read_u8().await.unwrap());
+        }
+        socket
+            .write_all(
+                format!(
+                    "HTTP/1.1 409 Conflict\r\n{ERROR_CODE_HEADER}: launch_indeterminate\r\nContent-Length: 100\r\n\r\n"
+                )
+                .as_bytes(),
+            )
+            .await
+            .unwrap();
+        headers_sent.send(()).unwrap();
+        let _ = body_released.await;
+    });
+    let mut request = tokio::spawn(async move {
+        client
+            .mutate_session(
+                "session",
+                &SessionMutation::Start(StartSessionBody::default()),
+                "epoch",
+            )
+            .await
+    });
+    headers_seen.await.unwrap();
+    let result = tokio::time::timeout(Duration::from_secs(1), &mut request).await;
+    let _ = release_body.send(());
+    server.await.unwrap();
+    if result.is_err() {
+        request.abort();
+        let _ = request.await;
+    }
+    assert!(
+        matches!(
+            result,
+            Ok(Ok(Err(DaemonClientError::Status {
+                status: StatusCode::CONFLICT,
+                code: Some(ApiErrorCode::LaunchIndeterminate),
+                ref body,
+                truncated: false,
+            }))) if body.is_empty()
+        ),
+        "finite refusal must precede response-body release: {result:?}"
+    );
+}
+
 #[tokio::test]
 async fn conflict_lifecycle_locked_maps_without_reading_body() {
     let (tx, rx) = tokio::sync::oneshot::channel();
@@ -878,6 +937,24 @@ async fn committed_mutation_errors_require_finite_code_and_matching_cursor() {
     for (status, code, epoch, revision, committed, invalid) in [
         (500, "start_failed", "epoch-1", "3", true, false),
         (409, "resume_failed", "epoch-1", "3", true, false),
+        (409, "launch_indeterminate", "epoch-1", "3", true, false),
+        (409, "launch_indeterminate", "foreign", "3", false, true),
+        (
+            409,
+            "launch_indeterminate",
+            "epoch-1",
+            "absent",
+            false,
+            true,
+        ),
+        (
+            409,
+            "launch_indeterminate",
+            "absent",
+            "absent",
+            false,
+            false,
+        ),
         (409, "purge_failed", "epoch-1", "3", true, false),
         (409, "managed_resume_refused", "epoch-1", "3", true, false),
         (
@@ -1037,6 +1114,30 @@ async fn committed_mutation_errors_require_finite_code_and_matching_cursor() {
     );
 }
 
+#[test]
+fn indeterminate_launch_never_reflects_private_probe_diagnostics() {
+    let error = DaemonClientError::Status {
+        status: StatusCode::CONFLICT,
+        code: Some(ApiErrorCode::LaunchIndeterminate),
+        body: "private-path=/secret/store credential=secret-token".into(),
+        truncated: false,
+    };
+    let public = error.to_string();
+    assert!(public.contains("could not be verified"));
+    assert!(!public.contains("committed"));
+    assert!(!public.contains("secret"));
+    let committed = DaemonClientError::Committed {
+        cursor: RuntimeCursor {
+            epoch: "epoch-1".into(),
+            revision: 3,
+        },
+        code: ApiErrorCode::LaunchIndeterminate,
+    };
+    let committed = committed.to_string();
+    assert!(committed.contains("committed"));
+    assert!(committed.contains("preserved"));
+}
+
 #[test]
 fn smart_rename_errors_do_not_reflect_agent_output() {
     for code in [
```

**File**: `docs/api.md` (modified, +19/-1)
```diff
@@ -1291,6 +1291,18 @@ epoch, with matching lifecycle generation, profile, and live terminal identity.
 A successful terminal restart can still have canonical status `Starting`.
 Clients must not wait for `Idle` as an additional attachment grant.
 
+An unproved terminal launch or readiness check can return HTTP `409` with
+`aoe-error-code: launch_indeterminate` and a finite `cause`: `command_timed_out`,
+`observation_failed`, `stabilization_expired`, `ownership_unproven`, or
+`non_exclusive_pane`. For `non_exclusive_pane`, inspect the extra panes or linked
+window. Use Stop, then Start if you intend to stop the session. A refusal is
+not a ready target or a confirmed Agent exit. The response retains a mutation
+receipt when launch state was committed; no wake message or pending send is
+delivered. Clients validate any committed receipt before classifying this refusal,
+without requiring a response body. See
+[Native Session Resume](guides/session-resume.md#pinning-or-resetting-a-conversation)
+for preservation and inspection guidance.
+
 ## GET and PUT /api/sessions/{id}/file
 
 GET accepts `?path=<relative-or-absolute-path>` and returns `content`, `is_binary`, `truncated`, `version`, and `edit_disabled_reason`. Add `editing=true` to request a version and edit-eligibility checks. `version_only=true` requests those checks without the content payload or an atomic-exchange probe. Reads may include out-of-project files proven by the Session's transcript; that provenance never grants writes. `version_only` polls may be served from a short-lived server cache, while PUT always rechecks content and Sandbox policy.
@@ -1519,7 +1531,7 @@ attachment is delivered. Genuine authority loss or an unknown outcome remains
 blocked until reconciled.
 
 A failed launch can still commit a lifecycle generation. The finite
-`aoe-error-code` values `start_failed`, `resume_failed`, and
+`aoe-error-code` values `start_failed`, `resume_failed`, `launch_indeterminate`, and
 `managed_resume_refused`, with valid same-epoch runtime receipt headers,
 acknowledge that preparation commit, not a successful
 launch. Clients must apply its snapshot before retrying. A later send or target
@@ -1528,6 +1540,12 @@ message delivery. Transport loss, local request-task failure, or malformed
 mutation receipts remain unknown; effect-free daemon refusals do not acknowledge
 a commit.
 
+A `launch_indeterminate` response with a valid committed receipt is a known
+refusal, not an unknown RPC outcome. It stays fenced until its snapshot is
+applied. The TUI then displays the refusal without quarantining the row or
+automatically attaching, sending, or replaying input; a new operation requires
+explicit user submission. Readiness itself remains unconfirmed.
+
 `409 managed_resume_refused` preserves the managed conversation. Its finite
 `aoe-managed-resume-cause` header supplies an application-owned recovery reason.
 The `omp_transcript_binding_required` cause identifies an absent OMP conversation
```

**File**: `docs/guides/session-resume.md` (modified, +42/-0)
```diff
@@ -6,6 +6,7 @@ Runtime conversation changes such as `/clear`, `/new`, fork, continue, or a fres
 
 Physical launch and pane adoption decisions probe the exact tmux name live.
 A cached tmux session snapshot cannot suppress recreation of a missing pane.
+If more than one agent pane could belong to the session, AoE refuses to launch another. Inspect the existing panes before retrying.
 
 ## Automatic capture matrix
 
@@ -88,6 +89,14 @@ conversation association on a subsequent launch without deleting the original tr
 
 Local diagnostics include the native refusal chain and any scope-retirement error; public recovery messages exclude both. If scope retirement remains unproven, inspect its diagnostic before retrying. A refused launch does not prove that every process in the outgoing scope has stopped.
 
+If AoE stops after dispatching a native launch but before saving its pane
+receipt, startup leaves that launch unverified. It cannot adopt a pane by
+name or prove that the original execution stopped from an empty socket.
+Inspect the existing pane before retrying. If you intend to replace its
+execution, use an explicit Restart, or Stop and then Start. If AoE refuses
+because ownership is unproven, verify the original execution independently
+before taking further action.
+
 | Context | `set-session-id` | Fork | Remedy |
 |---------|------------------|------|--------|
 | Unsandboxed Codex on a macOS host | Refused | Refused | Default restarts resume a [verified rollout](#supported-managed-contexts); otherwise clear the ID, restart, and run `/resume <id>` in Codex. A managed container with a local OpenAI API key supports all three |
@@ -114,6 +123,17 @@ This records an assertion about the intended native target, separately from any
 
 When a launch requests resume, AoE preserves an unknown stored ID and attempts it only when native execution resolves. A qualified capture can establish its binding. If the native resume probe fails, AoE preserves the ID, records a durable failure marker, and returns `resume_failed` without starting fresh in that call. The probe watches a host resume for about 2 seconds. A sandboxed resume of an agent whose detection can read idle from the screen, by a manifest rule other than its hook or title, is watched for up to 10 seconds, until the screen reads idle, because the agent starts inside the container after `docker exec` does. Other sandboxed agents get the host's probe.
 
+`launch_indeterminate` means AoE could not confirm that the agent is ready. This can happen when tmux cannot confirm which pane belongs to the launch or the pane still shows a shell at the readiness deadline. AoE preserves the existing runtime and conversation and does not send input or start fresh. Inspect the pane and restore tmux access before retrying. An explicit Stop remains available for an owned session.
+
+When local Restart needs to retry finalization, it prints `Restart finalization is pending. Retrying…`
+once on stderr and can spend about a minute waiting between attempts. It still reports
+an indeterminate launch and does not send input. If verification keeps failing,
+inspect the existing pane.
+To replace its execution, use an explicit Restart, or Stop and then Start.
+If ownership remains unproven, verify the original execution independently before taking further action.
+
+A sandboxed resume that still has no idle-screen evidence at its deadline remains indeterminate even if the pane is alive. If the agent window is split or linked to another session, revival cannot safely replace it. Use Stop, then Start if you intend to stop the session and its panes.
+
 Same-ID observations, including binding qualification and OMP launch confirmation, preserve the durable failure marker. Capturing a different ID clears it; an explicit `set-session-id` assertion or a successful launch can also clear it.
 
 On the next orchestrated restart or send-driven revival under `Default`, a resume-capable conversation with that marker starts fresh instead of repeating the probe. This applies to both restart policies, including when `auto_resume_on_restart = false`. The fresh launch abandons the AoE association with the old conversation, not its native transcript. CLI restart reports the fresh result; sends may then reach the new conversation.
@@ -124,6 +144,28 @@ To retry the original conversation through the restart cascade, first restore it
 
 Direct `aoe session start` keeps its separate policy: it may retry a previously failed ID when native execution and target validation succeed. It performs that shared preflight before replacing an ordinary dead pane, but does not run the cascade's final resume probe. A successful start therefore does not prove that the native conversation loaded.
 
+If AoE cannot prove that a switch to Terminal launched its own pane, it leaves the switch pending and preserves the existing pane and conversation.
+
+To recover an unproven terminal handoff, close its exact pane explicitly in tmux

```

**File**: `docs/plugin-api.md` (modified, +1/-0)
```diff
@@ -598,6 +598,7 @@ Status notifications follow canonical row adoption. Rejected or stale operations
 | `ignored` | The session is managed by another session and ignored; a plugin send is never delivered or allowed to clear the marker. A person must unignore it or reclaim ownership first. |
 | `rate_limited` | More than 600 messages per rolling hour for this plugin. A bucket of its own, separate from turns. |
 | `resume_failed` | A terminal session's agent could not resume. `data.resume_session_id` holds the preserved session id. |
+| `launch_indeterminate` | AoE could not confirm terminal readiness or pane ownership. The runtime and conversation are preserved; no input was sent. `data.cause` names the observation or ownership failure. Inspect the existing pane and follow the error message before sending again. |
 | `session_not_running` | A terminal pane vanished between the revive and the send. |
 | `session_transient` | A terminal session is mid-start or mid-stop; retry when it settles. |
 | `input_line_busy` | A terminal session's input box held text a person had not sent for the whole 3 s wait; nothing was typed. Retry once they send or clear it. |
```

**File**: `src/cli/session.rs` (modified, +224/-43)
```diff
@@ -1293,7 +1293,12 @@ async fn restart_all_sessions(profile: &str, parallel: usize) -> Result<()> {
             let title = inst.title.clone();
             let res = tokio::task::spawn_blocking(move || {
                 let result = inst.restart_with_size(size);
-                if result.is_ok() {
+                if matches!(
+                    result,
+                    Ok(StartOutcome::Fresh
+                        | StartOutcome::Resumed
+                        | StartOutcome::FreshAfterFailedResume { .. })
+                ) {
                     let file_watch = crate::file_watch::FileWatchService::noop();
                     crate::session::sync::capture_launched_session_id_blocking(
                         &mut inst,
@@ -1331,14 +1336,19 @@ async fn restart_all_sessions(profile: &str, parallel: usize) -> Result<()> {
             }
         }
         let id = inst_opt.as_ref().map(|i| i.id.clone()).unwrap_or_default();
-        if let Some(inst) = inst_opt {
+        if let Some(inst) =
+            inst_opt.filter(|_| !matches!(&result, Ok(StartOutcome::Indeterminate { .. })))
+        {
             restarted.push(inst);
         }
         match result {
             Ok(StartOutcome::ResumeFailed { sid }) => failed.push((
                 title,
                 format!("resume failed for sid {sid}; preserved for explicit retry"),
             )),
+            Ok(StartOutcome::Indeterminate { cause }) => {
+                failed.push((title, cause.message().to_owned()))
+            }
             Ok(StartOutcome::FreshAfterFailedResume { sid }) => {
                 fresh_after_failed_resume.push((title.clone(), sid));
                 succeeded.push((id, title));
@@ -1448,11 +1458,17 @@ async fn restart_session(profile: &str, args: SessionIdArgs) -> Result<()> {
     let mut working = inst.clone();
     working.source_profile = profile.to_string();
 
-    let outcome = working.restart_with_resume_policy(
+    let resume_result = match working.restart_with_retry_notice(
         crate::terminal::get_size(),
         false,
         crate::session::ResumeAttemptPolicy::HonorAutoResumeSetting,
-    )?;
+        || eprintln!("Restart finalization is pending. Retrying…"),
+    )? {
+        StartOutcome::Indeterminate { cause } => bail!("{}", cause.message()),
+        StartOutcome::ResumeFailed { sid } => Err(sid),
+        StartOutcome::FreshAfterFailedResume { sid } => Ok(Some(sid)),
+        StartOutcome::Resumed | StartOutcome::Fresh => Ok(None),
+    };
     let title = working.title.clone();
     let session_id = working.id.clone();
 
@@ -1487,19 +1503,13 @@ async fn restart_session(profile: &str, args: SessionIdArgs) -> Result<()> {
         );
     }
 
-    match outcome {
-        StartOutcome::ResumeFailed { sid } => {
-            bail!("Resume failed for sid {sid}; preserved for explicit retry");
-        }
-        StartOutcome::FreshAfterFailedResume { sid } => {
-            println!(
-                "Restarted session: {} (started fresh after a prior resume failed for sid {}; the old conversation remains in the agent's history)",
-                title, sid
-            );
-        }
-        StartOutcome::Resumed | StartOutcome::Fresh => {
-            println!("✓ Restarted session: {}", title);
-        }
+    match resume_result {
+        Err(sid) => bail!("Resume failed for sid {sid}; preserved for explicit retry"),
+        Ok(Some(sid)) => println!(
+            "Restarted session: {} (started fresh after a prior resume failed for sid {}; the old conversation remains in the agent's history)",
+            title, sid
+        ),
+        Ok(None) => println!("✓ Restarted session: {}", title),
     }
     Ok(())
 }
@@ -2656,32 +2666,99 @@ async fn set_session_id(profile: &str, args: SetSessionIdArgs) -> Result<()> {
     let lifecycle_lock = storage
         .acquire_instance_lifecycle_lock(&target_id)
         .context("failed to acquire instance resume-target lock")?;
-    let title = storage.update(|instances, _groups| {
-        super::patch_instance(instances, &target_id, |inst| {
-            let pending_recovery = inst.terminal_handoff.as_ref().map(|intent| (intent.id, intent.stage));
-            if let Some((_, stage)) = pending_recovery {
-                anyhow::ensure!(matches!(stage,
-                    crate::session::TerminalHandoffStage::TerminalCommitOwed
-                        | crate::session::TerminalHandoffStage::TerminalLaunchOwed),
-                    "terminal handoff must finish original retirement before its native target can change");
-                let pending = inst.terminal_handoff.as_ref().expect("pending recovery");
-                anyhow::ensure!(pending.final_event_seq.is_some(),
-                    "original retirement completion has not been durably captured");
-                anyhow::ensure!(pending.profile == storage.profile()
-                    && pending.profile_identity == storage.bound_profile_identity()?
-  
```

**File**: `src/hooks/command.rs` (modified, +44/-12)
```diff
@@ -81,17 +81,20 @@ pub(crate) fn status_command_for_event(
 /// sidecar is trustworthy because `aoe __extract-session-id` refuses daemon workers. A missing or
 /// malformed sidecar keeps the write, and so does a payload that is not compact JSON, which Claude
 /// emits.
-fn session_binding_guard() -> String {
-    // Both writers publish `session_id.<AOE_SESSION_SOURCE>` when the launch has a source.
+fn session_binding_guard(bound: bool) -> String {
     let leaf =
         "L=session_id; [ -z \"${AOE_SESSION_SOURCE:-}\" ] || L=\"session_id.$AOE_SESSION_SOURCE\"; ";
-    // The sidecar must pass the writer's own checks, else it is ignored like a missing one.
-    format!(
+    let mut read = format!(
         "SID=; {leaf}\
-         case \"$L\" in *[!0-9a-z._-]*) ;; *) {{ read SID < \"$D/$L\"; }} 2>/dev/null ;; esac; \
-         case \"$SID\" in \"\"|-*|*[!0-9a-zA-Z._-]*) ;; \
-         *) [ \"${{#SID}}\" -gt 256 ] || case \"$IN\" in *\\\"session_id\\\":\\\"$SID\\\"*) ;; *) exit 0 ;; esac ;; esac; "
-    )
+         case \"$L\" in *[!0-9a-z._-]*) ;; *) {{ read SID < \"$D/$L\"; }} 2>/dev/null ;; esac; "
+    );
+    if bound {
+        read.push_str(
+            "case \"$SID\" in \"\"|-*|*[!0-9a-zA-Z._-]*) ;; \
+             *) [ \"${#SID}\" -gt 256 ] || case \"$IN\" in *\\\"session_id\\\":\\\"$SID\\\"*) ;; *) exit 0 ;; esac ;; esac; ",
+        );
+    }
+    read
 }
 
 /// Matches the compact `"tool_name":"X"` bytes, which an escaped mention inside a JSON string
@@ -108,13 +111,13 @@ fn status_command_with_base(
     } else {
         ""
     };
-    let guard = if bound {
-        session_binding_guard()
+    let guard = if bound || matches!(target, HookInstallTarget::Host) {
+        session_binding_guard(bound)
     } else {
         String::new()
     };
     let write = if waiting_tools.is_empty() {
-        format!("printf {status} > \"$D/status\" 2>/dev/null; ")
+        format!("S={status}; printf {status} > \"$D/status\" 2>/dev/null; ")
     } else {
         let patterns: Vec<String> = waiting_tools
             .iter()
@@ -126,7 +129,20 @@ fn status_command_with_base(
             patterns = patterns.join("|")
         )
     };
-    hook_command_with_write(&format!("{read_stdin}{guard}{write}"), base, target)
+    let qualified_write = if matches!(target, HookInstallTarget::Host) {
+        "case \"${AOE_SESSION_SOURCE:-}\" in \"\"|*[!0-9a-f-]*) ;; \
+         *) case \"$SID\" in \"\"|-*|*[!0-9a-zA-Z._-]*) ;; \
+         *) if [ \"${#SID}\" -le 256 ]; then \
+         printf \"%s|%s\" \"$SID\" \"$S\" > \"$D/status.$AOE_SESSION_SOURCE\" 2>/dev/null; \
+         fi ;; esac ;; esac; "
+    } else {
+        ""
+    };
+    hook_command_with_write(
+        &format!("{read_stdin}{guard}{write}{qualified_write}"),
+        base,
+        target,
+    )
 }
 
 fn hook_command_with_base(status: &str, base: &str, target: HookInstallTarget) -> String {
@@ -827,6 +843,22 @@ mod tests {
                 want,
                 "{target:?} {env:?} {leaf} {id}"
             );
+            let qualified = inst.join(format!("status.{source}"));
+            if matches!(target, HookInstallTarget::Host)
+                && env == Some(source)
+                && leaf == format!("session_id.{source}")
+                && id == own
+            {
+                assert_eq!(
+                    std::fs::read_to_string(qualified).unwrap(),
+                    format!("{own}|running")
+                );
+            } else {
+                assert!(
+                    !qualified.exists(),
+                    "only the matching current host launch may publish readiness"
+                );
+            }
         }
     }
 
```

---

### Incident Patch 2: `5802fea0` (2026-12-15)
**Commit Message**: fix(server): stop tokenless requests from locking out the login page (#7031)

* test: red for 6957-pre-login-token-budget

* fix: 6957-pre-login-token-budget

* fix: scan presented tokens once and cover reason, /mcp and aoe-token rows

Correct the rate-limiting doc line and the AuthBudget::Token comment: budgets are per credential kind, and a missing token no longer counts.

* docs: name the MCP OAuth callback exception in the rate-limiting line

* fix(server): stop a rejected login session cookie spending the token budget

* fix(server): say the token budget counts only rejected tokens

* test(server): a wrong token beside a dead session cookie still spends a failure

**File**: `docs/guides/web-dashboard.md` (modified, +1/-1)
```diff
@@ -259,7 +259,7 @@ native clients on the owner-verified Unix API retain the local-owner exemption.
 - **Passphrase wall** (`--auth=passphrase`, or combined with token via `--passphrase`): an argon2-hashed passphrase gates `/login`. Sessions bind to a per-device secret in `localStorage`, so a leaked cookie alone is insufficient.
 - **Plugin icons**: with a passphrase configured, `/plugin-icons/{id}` needs a live login session but not its device binding, because an `<img>` load cannot send that header. Callers without a session get `401`. With token auth alone, the token is required as on any route.
 - **Plaintext refusal**: plain HTTP from a non-loopback peer gets `426` before authentication, so tokens and passphrases never cross a network in the clear. A TLS proxy or tunnel in front of a loopback bind is unaffected. A direct bind to a LAN or tailnet IP needs `--dangerously-allow-plaintext-remote` (per bind, logged at every start). Native clients likewise refuse to send a token or passphrase to a plaintext non-loopback endpoint.
-- **Rate limiting**: 5 failed logins from an IP trigger a 15-minute lockout.
+- **Rate limiting**: 5 rejected credentials of one kind (token, passphrase, or passkey) from an IP trigger a 15-minute lockout. A request that carries no credential doesn't count, except an MCP OAuth callback with no `state`, or with neither `code` nor `error`. A rejected login session cookie doesn't count either.
 - **Token rotation**: in `--remote` and `--tailnet` modes the token rotates every 4 hours with a 5-minute grace period for active sessions.
 - **Device tracking**: connected devices (the signed-in login sessions, with browser, origin IP, and last seen) are visible in Settings > Devices & passkeys (in the Access group), where you can revoke one device or sign every device out.
 - **Session persistence**: login sessions are persisted to an owner-only `login_sessions.toml` in the app dir, so signed-in devices survive an `aoe serve` restart instead of being re-prompted for the passphrase. A passphrase change drops every persisted session; set `auth.persist_sessions = false` to force re-authentication on every restart.
```

**File**: `src/server/auth.rs` (modified, +259/-11)
```diff
@@ -123,6 +123,13 @@ fn extract_ws_protocols(request: &Request) -> Vec<String> {
     protocols
 }
 
+/// The web client offers `aoe-auth` and `aoe-device.` sub-protocols with or without a token.
+fn presents_ws_token(request: &Request) -> bool {
+    extract_ws_protocols(request)
+        .iter()
+        .any(|proto| proto != "aoe-auth" && strip_ws_prefix(proto, "aoe-device").is_none())
+}
+
 /// Strip a possible trailing slash from a path so suffix matches are not bypassed by
 /// `/api/sessions/123/acp/prompt/` (axum routes both forms to the same handler).
 fn normalize_path(path: &str) -> &str {
@@ -1078,16 +1085,19 @@ pub async fn auth_middleware(
         if !is_machine_endpoint(path) {
             return next.run(request).await;
         }
-        let locked = state
-            .rate_limiter
-            .record_failure(client_ip, super::rate_limit::AuthBudget::Token)
-            .await;
-        let reason =
-            if extract_tokens(&request).is_empty() && extract_ws_protocols(&request).is_empty() {
-                "missing"
-            } else {
-                "invalid"
-            };
+        let tokens = extract_tokens(&request);
+        let presented_token =
+            tokens.iter().any(|(value, _)| !value.is_empty()) || presents_ws_token(&request);
+        let locked = presented_token
+            && state
+                .rate_limiter
+                .record_failure(client_ip, super::rate_limit::AuthBudget::Token)
+                .await;
+        let reason = if presented_token {
+            "invalid"
+        } else {
+            "missing"
+        };
         tracing::warn!(
             target: "auth.middleware",
             ip = %client_ip,
@@ -1096,14 +1106,26 @@ pub async fn auth_middleware(
             reason = %reason,
             "auth rejected"
         );
-        return (
+        let mut response = (
             StatusCode::UNAUTHORIZED,
             axum::Json(serde_json::json!({
                 "error": "unauthorized",
                 "message": "Invalid or missing auth token"
             })),
         )
             .into_response();
+        if tokens
+            .iter()
+            .any(|(_, source)| matches!(source, TokenSource::Cookie))
+        {
+            response.headers_mut().append(
+                header::SET_COOKIE,
+                build_cookie("", state.behind_tunnel, 0)
+                    .parse()
+                    .expect("cookie format must be valid"),
+            );
+        }
+        return response;
     };
 
     let derived_credential = derived_caller.is_some() || scoped_caller;
@@ -1822,6 +1844,232 @@ mod tests {
         }
     }
 
+    #[tokio::test]
+    async fn only_a_presented_credential_spends_the_token_budget() {
+        use crate::server::login::LoginManager;
+        use base64::engine::general_purpose::URL_SAFE_NO_PAD;
+        use base64::Engine;
+        use tower::ServiceExt;
+
+        struct Row {
+            label: &'static str,
+            uri: &'static str,
+            headers: Vec<(&'static str, String)>,
+            passphrase: bool,
+            behind_tunnel: bool,
+            failures: u32,
+            reason: &'static str,
+            token_cookie: Option<&'static str>,
+        }
+
+        const CLEARED: &str = "aoe_token=; HttpOnly; SameSite=Strict; Path=/; Max-Age=0";
+        const CLEARED_SECURE: &str =
+            "aoe_token=; HttpOnly; SameSite=Strict; Path=/; Max-Age=0; Secure";
+        const API: &str = "/api/login/status";
+        const WS: &str = "/api/sessions/status/ws";
+
+        let device_secret = URL_SAFE_NO_PAD.encode([0xAB; 32]);
+        let device_protocol = format!("aoe-device.{device_secret}");
+        let upgrade = |protocols: &str| {
+            vec![
+                ("connection", "upgrade".to_string()),
+                ("upgrade", "websocket".to_string()),
+                ("sec-websocket-version", "13".to_string()),
+                ("sec-websocket-key", "dGhlIHNhbXBsZSBub25jZQ==".to_string()),
+                ("sec-websocket-protocol", protocols.to_string()),
+            ]
+        };
+        let row = |label, uri, headers: Vec<(&'static str, String)>, failures, token_cookie| Row {
+            label,
+            uri,
+            headers,
+            passphrase: false,
+            behind_tunnel: false,
+            failures,
+            reason: if failures == 0 { "missing" } else { "invalid" },
+            token_cookie,
+        };
+
+        let rows = vec![
+            row("no credential", API, vec![], 0, None),
+            row("no credential on mcp", "/mcp", vec![], 0, None),
+            row(
+                "whitespace bearer",
+                API,
+                vec![("authorization", "Bearer   ".to_string())],
+                0,
+                None,
+            ),
+            row(
+                "empty token query",
+                "/api/login/status?token=",
+                vec![],
+                0,
+         
```

**File**: `src/server/rate_limit.rs` (modified, +1/-1)
```diff
@@ -20,7 +20,7 @@ const COALESCE_WINDOW: std::time::Duration = std::time::Duration::from_millis(50
 /// Successful authentication clears only its own credential's failure budget.
 #[derive(Debug, Clone, Copy, PartialEq, Eq, Hash)]
 pub enum AuthBudget {
-    /// Rejected or missing token / login session.
+    /// Rejected token.
     Token,
     /// Rejected passphrase on login or step-up elevation.
     Passphrase,
```

---

### Incident Patch 3: `332627ae` (2026-12-15)
**Commit Message**: fix(acp): scope queue clears to selected prompt ids (#6813)

* fix(acp): scope queue clears to selected prompt ids

* test(acp): allow the queue route fixture host

* fix(acp): reconcile refused and interrupted queue clears

* fix(acp): verify queue clear pauses before deleting

* fix(acp): keep queue clear pauses across tab edits

Store each Clear pause independently of pending draft text. Keep unconfirmed rows paused while their drafts can still be replayed, and release only the attempt that received a refusal.

* fix(acp): keep queue clear pauses when storage reads fail

Remember each recorded Clear in the current page so reopening a Session cannot replay its selected drafts during a storage outage. Release only the refused attempt and retire completed scopes with their durable marks.

* fix(acp): retain restored queue clear pauses

Use one page snapshot for saved and restored Clear attempts. Refresh it from storage when readable and reuse it for replay checks on read failure. Release and retire attempts by their storage keys.

* fix(acp): reconcile scoped clears with the visible queue

Retire lost enqueue receipts when a queue read confirms the row. Keep the Clear deadline off 

**File**: `aoe-daemon-client/src/error.rs` (modified, +7/-1)
```diff
@@ -50,6 +50,7 @@ pub enum ApiErrorCode {
     PinSelectionRefused,
     PinNamespaceBusy,
     OutcomeUnconfirmed,
+    QueueClearNotSaved,
     /// The project path is not a directory on the Daemon host.
     WorkingDirMissing,
     /// A worktree checkout named a branch that exists neither locally nor on a remote.
@@ -162,6 +163,7 @@ impl ApiErrorCode {
             Self::PinSelectionRefused => "pin_selection_refused",
             Self::PinNamespaceBusy => "pin_namespace_busy",
             Self::OutcomeUnconfirmed => "outcome_unconfirmed",
+            Self::QueueClearNotSaved => "queue_clear_not_saved",
             Self::WorkingDirMissing => "working_dir_missing",
             Self::BranchNotFound => "branch_not_found",
             Self::UnknownImage => "unknown_image",
@@ -309,7 +311,9 @@ impl ApiErrorCode {
             | Self::PluginTreeHashMismatch
             | Self::McpAuthFailed => StatusCode::BAD_GATEWAY,
             Self::SmartRenameTimeout => StatusCode::GATEWAY_TIMEOUT,
-            Self::StartFailed | Self::SandboxMigrationFailed => StatusCode::INTERNAL_SERVER_ERROR,
+            Self::StartFailed | Self::SandboxMigrationFailed | Self::QueueClearNotSaved => {
+                StatusCode::INTERNAL_SERVER_ERROR
+            }
             Self::PinSelectionRefused | Self::SetBaseSelectionRefused => {
                 StatusCode::UNPROCESSABLE_ENTITY
             }
@@ -373,6 +377,7 @@ impl ApiErrorCode {
             b"pin_selection_refused" => Self::PinSelectionRefused,
             b"pin_namespace_busy" => Self::PinNamespaceBusy,
             b"outcome_unconfirmed" => Self::OutcomeUnconfirmed,
+            b"queue_clear_not_saved" => Self::QueueClearNotSaved,
             b"agent_hooks_not_approved" => Self::AgentHooksNotApproved,
             b"resume_failed" => Self::ResumeFailed,
             b"launch_indeterminate" => Self::LaunchIndeterminate,
@@ -1181,6 +1186,7 @@ mod tests {
             PinSelectionRefused,
             PinNamespaceBusy,
             OutcomeUnconfirmed,
+            QueueClearNotSaved,
             WorkingDirMissing,
             BranchNotFound,
             UnknownImage,
```

**File**: `docs/api.md` (modified, +1/-1)
```diff
@@ -1804,7 +1804,7 @@ An ACP replay returns `202` with `disposition: "replayed"` and an `outcome`:
 - `queued` includes `queued_id`. Read the current queue for the row.
 - `delivered` means the Daemon submitted the prompt to its worker command queue,
   or confirmed a driven session reset. The worker may still be processing the command.
-- `cleared` means the row was removed without delivery.
+- `cleared` means the ID was cancelled before delivery, even if the cancellation arrived before the enqueue.
 - `delivery_unknown` means the Daemon could not confirm a worker handoff.
   The Daemon keeps the ID reserved. If the prompt came from the queue, its row
   holds the queue until the row is removed.
```

**File**: `docs/development/internals/structured-view.md` (modified, +21/-1)
```diff
@@ -286,6 +286,26 @@ Raw event frames still stream for what the daemon does not model (worker lifecyc
 
 The daemon also owns prompt dispatch: `POST /acp/prompt` runs `acp::dispatch::decide` and returns `sent`, `steered`, or `queued`, and the server-owned queue persists follow-ups until its turn-end drain. Cancelling and compacting turns always queue; a dormant worker is sent the prompt so the request wakes it.
 
+`PATCH /api/sessions/{id}/queue` requires a JSON body such as `{"remove_ids":["prompt-id"]}`.
+Send the IDs selected at the time of Clear, including pending messages.
+The Daemon rejects the entire request with `422` if the list contains
+an empty ID or more than 200 entries, counting duplicates. An empty list
+is a no-op. Missing or malformed scopes return a client error.
+A `204` confirms that the Daemon removed matching rows and saved cancellation
+receipts for selected IDs, including those still in transit from another tab.
+Duplicate IDs have no additional effect. Attachment cleanup is best-effort.
+
+A late enqueue cannot restore a cancelled ID even after a restart.
+Single DELETE also cancels an enqueue that has not arrived yet and still
+returns `404`. Both operations preserve existing delivery outcomes.
+See [prompt retries](../../api.md#retrying-a-structured-view-prompt) for replay responses.
+
+A failed write with a completed rollback returns `500` with
+`AoE-Error-Code: queue_clear_not_saved`. A `503` with
+`AoE-Error-Code: outcome_unconfirmed` means the write may have succeeded.
+Always retry with the original IDs. A `405` indicates an older Daemon.
+Never fall back to bulk `DELETE`, which ignores the selection on older Daemons.
+
 ## Retained history consistency
 
 Retained page identity combines the event-store incarnation with the session
@@ -317,7 +337,7 @@ cursor includes the maximum stored signed sequence rather than dropping it.
 
 Transcripts persist in a SQLite event log. The web client mirrors each session's reduced state into `localStorage` (`aoe:acp-state:v1:<sessionId>`, 7-day expiry, full replay past the origin quota) so a reload hydrates instantly and fetches only the seq delta.
 
-Unconfirmed queued prompts without attachments are persisted separately per row under `aoe:acp-pending:v1:<sessionId>:<rowId>` (7-day expiry; attachment rows are excluded to protect origin quota), while confirmed or removed rows write a terminal tombstone under `aoe:acp-pending-done:v1:<sessionId>:<rowId>` before deleting the pending entry. When a tab reloads or opens a session, `withStoredPendingRows` and `adoptPendingRows` merge active pending entries from other tabs and drop any legacy transcript copy that another tab already marked done, so edits never resurrect a confirmed or cancelled prompt. `clearAcpCache` removes all three key families (per session on session delete, and globally on logout).
+Unconfirmed queued prompts without attachments are persisted separately per row under `aoe:acp-pending:v1:<sessionId>:<rowId>` (7-day expiry; attachment rows are excluded to protect origin quota), while confirmed or removed rows write a terminal tombstone under `aoe:acp-pending-done:v1:<sessionId>:<rowId>` before deleting the pending entry. When a tab reloads or opens a session, `withStoredPendingRows` and `adoptPendingRows` merge active pending entries from other tabs and drop any legacy transcript copy that another tab already marked done, so edits never resurrect a confirmed or cancelled prompt. A pending Clear stores its selected draft IDs separately under `aoe:acp-queue-clear:v1:<sessionId>:<attemptId>` to prevent replay across reloads. A refusal releases that attempt. Other open tabs retry messages they skipped once no pause or terminal mark blocks them. `clearAcpCache` removes all four key families (per session on session delete, and globally on logout).
 
 Native ACP HTTP history decodes each existing JSON replay page incrementally, with a fixed-size read buffer and no copy of the entire encoded body. Replay pages and individual events or rows may exceed 16 MiB; the generic daemon response decoder remains size-bounded. The native history decoder retains the 15-second body-read deadline, requires a complete valid document through EOF, and cancels a pending body read if its caller is dropped. Count-based paging and raw/rows cursor metadata are unchanged. This does not change the pre-existing WebSocket message limits.
 
```

**File**: `docs/structured-view/interface.md` (modified, +8/-4)
```diff
@@ -55,7 +55,7 @@ The approval shelf shows the request itself above its buttons: the command or pa
 | Any         | `Ctrl+C`        | Cancel the in-flight prompt |
 | Any         | `Ctrl+Q`        | Leave the structured view |
 | Any         | `Ctrl+O`        | Open the session in the web dashboard |
-| Any         | `Ctrl+X`        | Clear every queued prompt |
+| Any         | `Ctrl+X`        | Clear the prompts counted in the queue strip |
 | Any         | `Ctrl+T`        | Stop the newest running subagent; the turn continues |
 | Any         | Click the transcript | Focus the transcript |
 
@@ -103,11 +103,15 @@ The composer keeps messages the session cannot accept yet:
 
 The daemon owns the queue, so any client reads the same entries and they survive a page reload, a reconnect, and leaving the view. Queued attachment bytes become eligible for periodic cleanup 24 hours after queueing; a drain batch is dropped unsent only when it has neither text nor remaining attachments, otherwise it is sent without the cleaned-up ones.
 
-In the dashboard, **Clear all** waits for earlier sends. If you press Send while Clear is pending, the composer keeps the draft and its files. An unchanged draft sends when the result is known while you stay in the session. If you leave the session or reload during the wait, you can send the draft yourself once that Clear has finished.
+In a collapsed dashboard queue, the Clear button counts the messages on screen. **Clear 1 shown** targets only the first message. Expand the queue to use **Clear all**. If the expanded queue has more than 200 messages, **Clear first 200** leaves the rest in order. In the TUI, **Ctrl+X** covers the rows counted in the queue strip when you press it. Prompts queued after either action stay queued.
 
-If the dashboard cannot confirm a Clear it already sent, it pauses sending in that session and keeps the draft. A later confirmation or refusal lets you send again. If the browser's request ends without a clear result, click **Resume sending** to refresh the queue, then send the draft yourself. An earlier Clear can still finish after you resume or reload and remove a later queued message.
+The dashboard can clear a selected message while it is still uploading. Hidden messages keep sending in order. Once Clear succeeds, a late retry from another tab cannot put a selected message back in the queue.
 
-In the dashboard, a message you send while an earlier one is still being sent waits in the queued strip, where you can edit or remove it. Each earlier message holds back the next one for at most 15 seconds, plus about 5 seconds per MB of attachments. A waiting message with attachments is lost if you reload the page.
+If you press Send while Clear is pending, the composer keeps the draft and its files. An unchanged draft sends when the result is known while you stay in the session. If you leave the session or reload during the wait, you can send the draft yourself when you return.
+
+If the dashboard cannot confirm a Clear, it retries once with the same row IDs. Sending pauses in that session and the composer keeps the draft. If the result remains unknown, click **Resume sending** to refresh the queue, then send the draft yourself. The browser won't resend messages marked **Paused**, even if you reopen the chat. Use the row's remove button to discard a paused message.
+
+In the dashboard, a message you send while an earlier one is still being sent waits in the queued strip, where you can edit or remove it. Clear cancels selected waiting messages immediately, even if the server refuses to clear other rows. Each earlier message holds back the next one for at most 15 seconds, plus about 5 seconds per MB of attachments. A waiting message with attachments is lost if you reload the page.
 
 Click a queued row to edit it inline (on a touch-only device, tap it and tap ✓ to save), or, with the composer empty and the caret at the start, press `↑` to pull the most recent queued prompt back in; `↑` and `↓` walk the queue and restore your draft once you step past the newest. A banner (TUI: the composer border title) reads **Editing queued message N of M** while you recall, `Esc` abandons the edit, and sending updates that entry in place rather than queueing a duplicate.
 
```

**File**: `src/acp/client/http.rs` (modified, +10/-3)
```diff
@@ -151,6 +151,8 @@ pub enum HttpError {
     PluginAlreadyInstalled,
     #[error("subagent cannot be cancelled")]
     SubagentNotCancellable,
+    #[error("the daemon does not support clearing selected queued prompts; upgrade or restart it")]
+    ScopedQueueClearUnsupported,
     #[error(
         "that turn is no longer running (current turn_seq: {}, highest_seq: {highest_seq}); nothing was changed",
         turn_seq.map_or_else(|| "none".to_string(), |s| s.to_string())
@@ -979,14 +981,19 @@ impl HttpClient {
         Ok(())
     }
 
-    /// `DELETE /api/sessions/{id}/queue`: drop every queued prompt.
-    pub async fn queue_clear(&self, session_id: &str) -> Result<(), HttpError> {
+    /// `PATCH /api/sessions/{id}/queue`: remove the supplied row ids.
+    pub async fn queue_clear(&self, session_id: &str, ids: &[&str]) -> Result<(), HttpError> {
         let url = format!(
             "{}/api/sessions/{}/queue",
             self.endpoint.base_url,
             path_segment(session_id)?
         );
-        let res = self.execute(self.http.delete(&url)).await?;
+        // A legacy Daemon can only clear the whole queue via DELETE.
+        let body = serde_json::json!({ "remove_ids": ids });
+        let res = self.execute(self.http.patch(&url).json(&body)).await?;
+        if res.status() == StatusCode::METHOD_NOT_ALLOWED {
+            return Err(HttpError::ScopedQueueClearUnsupported);
+        }
         check_status(res, session_id)?;
         Ok(())
     }
```

**File**: `src/server/access.rs` (modified, +2/-2)
```diff
@@ -423,7 +423,7 @@ pub(super) const CITYHALL_MUTATION_ALLOW: &[(&str, &str)] = &[
     ("POST", "/api/sessions/{id}/acp/elicitations/{nonce}"),
     // Server-owned prompt queue.
     ("POST", "/api/sessions/{id}/queue"),
-    ("DELETE", "/api/sessions/{id}/queue"),
+    ("PATCH", "/api/sessions/{id}/queue"),
     ("PATCH", "/api/sessions/{id}/queue/{promptId}"),
     ("DELETE", "/api/sessions/{id}/queue/{promptId}"),
     // Curated settings surfaces (the handlers field-filter / strip color-mode).
@@ -2333,7 +2333,7 @@ mod tests {
         ("PATCH", "/api/sessions/{id}/pin", Elevation::NotElevated, "{}"),
         ("POST", "/api/sessions/{id}/projects", Elevation::NotElevated, "{}"),
         ("POST", "/api/sessions/{id}/purge/abandon", Elevation::NotElevated, "{}"),
-        ("DELETE", "/api/sessions/{id}/queue", Elevation::NotElevated, "{}"),
+        ("PATCH", "/api/sessions/{id}/queue", Elevation::NotElevated, r#"{"remove_ids":[]}"#),
         ("POST", "/api/sessions/{id}/queue", Elevation::NotElevated, "{}"),
         ("DELETE", "/api/sessions/{id}/queue/{promptId}", Elevation::NotElevated, "{}"),
         ("PATCH", "/api/sessions/{id}/queue/{promptId}", Elevation::NotElevated, "{}"),
```

**File**: `src/server/api/mod.rs` (modified, +1/-1)
```diff
@@ -2137,6 +2137,7 @@ mod tests {
             ("POST", "/api/sessions/missing/acp/config-option"),
             ("POST", "/api/sessions/missing/acp/disable"),
             ("POST", "/api/sessions/missing/queue"),
+            ("PATCH", "/api/sessions/missing/queue"),
             ("PATCH", "/api/sessions/missing/queue/p1"),
             ("POST", "/api/sessions/missing/acp/approvals/n1"),
             ("POST", "/api/sessions/missing/acp/elicitations/n1"),
@@ -2147,7 +2148,6 @@ mod tests {
             ("DELETE", "/api/projects/work"),
             ("DELETE", "/api/suggestions/presets"),
             ("DELETE", "/api/suggestions/mappings"),
-            ("DELETE", "/api/sessions/missing/queue"),
             ("DELETE", "/api/sessions/missing/queue/p1"),
         ];
         const READS: &[&str] = &[
```

**File**: `src/server/api/queue.rs` (modified, +309/-9)
```diff
@@ -20,7 +20,7 @@ use super::acp::validate_attachments;
 use super::read_only_block;
 use crate::acp::dispatch::PromptReceipt;
 use crate::acp::protocol::PromptAttachmentUpload;
-use crate::daemon::PromptAttachmentRef;
+use crate::daemon::{ApiErrorCode, PromptAttachmentRef};
 use crate::server::api::sessions::cityhall_block_non_structured;
 use crate::server::session_service::{
     EditQueuedOutcome, PromptAdmission, QueuePersistFailed, QueueRoom, QueueSender,
@@ -52,8 +52,15 @@ pub struct EditRequest {
     pub text: String,
 }
 
+#[derive(Debug, Deserialize)]
+pub struct ClearRequest {
+    pub remove_ids: Vec<String>,
+}
+
 const QUEUE_SAVE_FAILED: &str = "the queue change could not be saved; try again";
 const MAX_PROMPT_ID_BYTES: usize = 256;
+// Leave room for local pending rows alongside a full server queue.
+const MAX_CLEAR_IDS: usize = 2 * MAX_QUEUED_PROMPTS_PER_SESSION;
 
 pub(super) fn validate_new_prompt_id(id: &str) -> Result<(), String> {
     if id.is_empty() || id.len() > MAX_PROMPT_ID_BYTES {
@@ -288,7 +295,7 @@ pub(super) async fn buffer_and_enqueue(
             drop_blobs();
             Err((StatusCode::NOT_FOUND, "session not found".to_string()))
         }
-        Err(QueuePersistFailed) => {
+        Err(_) => {
             drop_blobs();
             Err((
                 StatusCode::INTERNAL_SERVER_ERROR,
@@ -382,24 +389,52 @@ pub async fn queue_remove(
     {
         Ok(Ok(true)) => StatusCode::NO_CONTENT.into_response(),
         Ok(Ok(false)) => (StatusCode::NOT_FOUND, "queued prompt not found").into_response(),
-        _ => (StatusCode::INTERNAL_SERVER_ERROR, QUEUE_SAVE_FAILED).into_response(),
+        Ok(Err(error)) => queue_clear_error(error),
+        Err(_) => queue_clear_error(QueuePersistFailed::Unconfirmed),
     }
 }
 
-/// `DELETE /api/sessions/{id}/queue`: drop every queued prompt.
+/// `PATCH /api/sessions/{id}/queue`: remove the supplied row ids.
 pub async fn queue_clear(
     State(state): State<Arc<AppState>>,
     Path(id): Path<String>,
+    req: Result<Json<ClearRequest>, JsonRejection>,
 ) -> impl IntoResponse {
     if let Some(resp) = cityhall_block_non_structured(&state, &id).await {
         return resp;
     }
     if let Some(resp) = read_only_block(&state) {
         return resp;
     }
-    match tokio::spawn(async move { state.session_service.clear_queued_prompts(&id).await }).await {
-        Ok(Ok(())) => StatusCode::NO_CONTENT.into_response(),
-        _ => (StatusCode::INTERNAL_SERVER_ERROR, QUEUE_SAVE_FAILED).into_response(),
+    let Json(ClearRequest { remove_ids: ids }) = match req {
+        Ok(j) => j,
+        Err(rej) => return rej.into_response(),
+    };
+    if ids.len() > MAX_CLEAR_IDS || ids.iter().any(String::is_empty) {
+        return (
+            StatusCode::UNPROCESSABLE_ENTITY,
+            format!("expected at most {MAX_CLEAR_IDS} non-empty prompt IDs"),
+        )
+            .into_response();
+    }
+    match tokio::spawn(async move { state.session_service.clear_queued_prompts(&id, ids).await })
+        .await
+        .unwrap_or(Err(QueuePersistFailed::Unconfirmed))
+    {
+        Ok(()) => StatusCode::NO_CONTENT.into_response(),
+        Err(error) => queue_clear_error(error),
+    }
+}
+
+fn queue_clear_error(error: QueuePersistFailed) -> axum::response::Response {
+    match error {
+        QueuePersistFailed::RolledBack => {
+            super::text_error_with_code_header(ApiErrorCode::QueueClearNotSaved, QUEUE_SAVE_FAILED)
+        }
+        QueuePersistFailed::Unconfirmed => super::text_error_with_code_header(
+            ApiErrorCode::OutcomeUnconfirmed,
+            "the queue change could not be confirmed; check the queue",
+        ),
     }
 }
 
@@ -409,6 +444,224 @@ mod tests {
     use crate::session::Instance;
     use std::time::Duration;
 
+    #[tokio::test]
+    async fn queue_patch_requires_a_scope_and_cleans_only_matching_rows() {
+        use crate::server::peer::ConnectionPeer;
+        use axum::body::{to_bytes, Body};
+        use axum::extract::ConnectInfo;
+        use axum::http::{Method, Request};
+        use tower::ServiceExt;
+
+        let _app_dir = crate::session::test_support::isolate_app_dir();
+        let session = |id: &str| {
+            let mut inst = Instance::new(id, "/tmp/aoe-scoped-clear");
+            inst.id = id.into();
+            inst.view = crate::session::View::Structured;
+            inst
+        };
+        let state = crate::server::test_support::build_test_app_state_with_policy(
+            vec![session("target"), session("other")],
+            vec!["localhost".into()],
+            Vec::new(),
+            None,
+        );
+        crate::server::test_support::seed_native_rows_for_test(&state).await;
+        let blob = |id: &str| crate::acp::event_store::AttachmentBlob {
+            id: id.into(),
+            kind: crate::daemon::PromptAttachmentKind::Resource,
+            mime_type: "text/plain".into(),
+            name: None,
+           
```

#### Recent Merged Pull Requests:
- **PR #7050** (2026-12-15): fix(web): keep focus and start failures right when a state card leaves (@klubrake)
- **PR #7048** (2026-12-15): feat(web): render tool inputs and outputs by what they hold (@cwrau)
- **PR #7043** (2026-12-15): fix(mcp): follow the project sandbox setting when create_session omits it (@Wh-tjsxi)
- **PR #7032** (2026-12-15): fix(status): serve an idle plugin-hook agent as idle, not running (@JoaoAnt42)
- **PR #7031** (2026-12-15): fix(server): stop tokenless requests from locking out the login page (@JoaoAnt42)
- **PR #7030** (2026-12-15): fix(web): keep the page in use when a Settings page appears late (@JoaoAnt42)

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

## X. session): preserve runtimes on indeterminate probes

**RULE**:
When implementing operations in `aoe-daemon-client/src/error.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in agent-of-empires/agent-of-empires. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `7283c0eb`: session): preserve runtimes on indeterminate probes. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `aoe-daemon-client/src/error.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
    LaunchIndeterminate,
            Self::LaunchIndeterminate => "launch_indeterminate",
            | Self::LaunchIndeterminate
            b"launch_indeterminate" => Self::LaunchIndeterminate,
            (
                StatusCode::CONFLICT,
                "launch_indeterminate",
                false,
                Some(ApiErrorCode::LaunchIndeterminate),
            ),
            (
                StatusCode::INTERNAL_SERVER_ERROR,
                "launch_indeterminate",
                false,
                None,
            ),
            LaunchIndeterminate,
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `7283c0eb` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

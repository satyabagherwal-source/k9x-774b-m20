# Domain I — Content & Information Intelligence: Content & Information Intelligence: agent-of-empires-agent-of-empires-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "agent-of-empires-agent-of-empires-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-20T21:43:18.534Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-agent-of-empires-agent-of-empires-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [agent-of-empires-agent-of-empires-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-20T21:43:18.534Z`  
> **Learning ID**: `LEARN-EVO-agent-of-empires-agent-of-empires-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain I (Content & Information Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), H (Technical Construction Intelligence), K (Quality & Verification Intelligence), L (Deployment & Operations Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), F (Design Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence), E (Creative Intelligence)
- **Confidence Rating**: 59%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from agent-of-empires-agent-of-empires-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/agent-of-empires-agent-of-empires-learnings.md`  
> **Source**: github ([https://github.com/agent-of-empires/agent-of-empires](https://github.com/agent-of-empires/agent-of-empires))  
> **Source Version**: `75582d9e`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-20T21:43:07.777Z  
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
> **Harvest Timestamp**: 2026-12-20T21:43:07.541Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `agent-of-empires/agent-of-empires`
- **Description**: Manage multiple Claude Code, OpenCode agents from either TUI or Web for easy access on mobile. Also supports Mistral Vibe, Codex CLI, Gemini CLI, Pi.dev, Copilot CLI, Factory Droid Coding.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 5508 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: Cargo.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `acp-worker/aoe-agent/src/acpError.ts`
```
/**
 * Failure text for a tool's ACP request. The daemon keeps the JSON-RPC
 * `message` generic and puts the reason in `data`, so a bare rethrow reaches
 * the model as "Internal error" with the reason dropped.
 *
 * Its own module so it is testable: `index.ts` calls `main()` at module scope,
 * so importing it from a test would connect to stdio.
 */

import * as acp from "@agentclientprotocol/sdk";

function reason(err: acp.RequestError): string {
  const data = err.data;
  if (typeof data === "string" && data.trim()) return data.trim();
  if (typeof data !== "string" && data != null) return JSON.stringify(data);
  // Without usable data only the code distinguishes one refusal from another.
  return `${err.message} (code ${err.code})`;
}

/** Wrap `err` with the request `method` and its reason, keeping `err` as the cause. */
export function acpFailure(method: string, err: unknown): Error {
  const detail =
    err instanceof acp.RequestError
      ? reason(err)
      : err instanceof Error
        ? err.message
        : String(err);
  return new Error(`${method} failed: ${detail}`, { cause: err });
}

```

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

### Core Architecture Module: `acp-worker/aoe-agent/src/editTool.ts`
```
/**
 * Exact-text replacement for the `Edit` tool.
 *
 * The adapter exposes Read, Write and Bash, so changing one line of an
 * existing file means rewriting the whole file through Write. A model that
 * only has whole-file writes edits less and burns its budget re-emitting
 * files it does not mean to change; an exact replacement keeps the change
 * proportional to the edit.
 *
 * Its own module so it is testable: `index.ts` calls `main()` at module
 * scope.
 */

/** A refused replacement: the caller turns this into the tool's error. */
export class EditError extends Error {}

/** The edited file and how many occurrences changed. */
export interface EditResult {
  content: string;
  replacements: number;
}

/**
 * Replace `oldString` with `newString` in `content`.
 *
 * `oldString` must occur exactly once unless `replaceAll` is set, so a
 * replacement cannot silently land in the wrong place. An empty `oldString`
 * is refused: it would insert text between every character.
 */
export function applyEdit(
  content: string,
  oldString: string,
  newString: string,
  replaceAll = false,
): EditResult {
  if (oldString === "") {
    throw new EditError("old_string must not be empty");
  }
  if (oldString === newString) {
    throw new EditError("old_string and new_string are identical");
  }

  if (replaceAll) {
    const occurrences = countOccurrences(content, oldString);
    if (occurrences === 0) {
      throw new EditError("old_string was not found in the file");
    }
    return {
      content: content.split(oldString).join(newString),
      replacements: occurrences,
    };
  }

  // Every start position counts here, so `aa` in `aaa` is ambiguous even
  // though the two matches overlap.
  const starts = countStarts(content, oldString);
  if (starts === 0) {
    throw new EditError("old_string was not found in the file");
  }
  if (starts > 1) {
    throw new EditError(
      `old_string occurs ${starts} times; add more surrounding text or set replace_all`,
    );
  }
  return { content: content.replace(oldString, () => newString), replacements: 1 };
}

/** Matches `split`/`join`, so the `replace_all` count matches what it writes. */
function countOccurrences(haystack: string, needle: string): number {
  let count = 0;
  let index = haystack.indexOf(needle);
  while (index !== -1) {
    count += 1;
    index = haystack.indexOf(needle, index + needle.length);
  }
  return count;
}

/** Counts every start position, including overlapping matches. */
function countStarts(haystack: string, needle: string): number {
  let count = 0;
  let index = haystack.indexOf(needle);
  while (index !== -1) {
    count += 1;
    index = haystack.indexOf(needle, index + 1);
  }
  return count;
}

```

### Core Architecture Module: `acp-worker/aoe-agent/src/fileQueue.ts`
```
/**
 * Serialization for tools that read-modify-write a file.
 *
 * `Edit` reads a whole file and writes it back, so two mutations that
 * interleave can lose the earlier write. Per-path keys cannot cover mapped
 * sandbox paths (two spellings resolving to one host file) or a path whose
 * identity changes when a write creates it, so `Write` and `Edit` share one
 * queue instead.
 */

/** The tail of the mutation queue; each task waits for the previous one. */
let tail: Promise<unknown> = Promise.resolve();

/** Run `task` after every earlier mutation has settled. */
export async function serializeMutation<T>(task: () => Promise<T>): Promise<T> {
  const current = tail.then(task);
  tail = current.catch(() => undefined);
  return current;
}

/** Stop a queued file operation whose turn is already cancelled. */
export function throwIfAborted(signal: AbortSignal): void {
  if (signal.aborted) throw new Error("the turn was cancelled");
}

```

### Core Architecture Module: `acp-worker/aoe-agent/src/history.ts`
```
/**
 * Turn history for the model across ACP prompts.
 *
 * The ACP loop streams tool calls and their results to the client, but only
 * the assistant's text was kept in `session.messages`, so the next prompt
 * carried no record of what the session read, ran, or edited. A follow-up
 * then re-explored the repository from scratch. These helpers build the
 * assistant and tool messages that keep that record valid for the provider.
 *
 * Its own module so it is testable: `index.ts` calls `main()` at module
 * scope.
 */

/** One tool call the model asked for during a turn. */
export interface RecordedToolCall {
  toolCallId: string;
  toolName: string;
  input: unknown;
  /** True when the SDK rejected the call's arguments against the schema. */
  invalid?: boolean;
}

/** One tool result, paired with the call it answers. */
export interface RecordedToolResult {
  toolCallId: string;
  toolName: string;
  output: unknown;
  failed: boolean;
}

/**
 * One streamed event of a turn, tagged with the SDK step that produced it.
 * A step is one model call: its text and the calls that call made.
 */
export type TurnEvent =
  | { kind: "text"; step: number; text: string }
  | { kind: "call"; step: number; call: RecordedToolCall }
  | { kind: "result"; step: number; result: RecordedToolResult };

export interface AssistantHistoryPart {
  type: "text" | "tool-call";
  text?: string;
  toolCallId?: string;
  toolName?: string;
  input?: unknown;
}

export interface ToolHistoryPart {
  type: "tool-result";
  toolCallId: string;
  toolName: string;
  output: { type: "json" | "error-text"; value: unknown };
}

/**
 * A single tool result or input string larger than this is replaced by a
 * preview. Every stored result is resent on each prompt, so a few large Reads
 * would otherwise carry the session past the model's context window.
 */
export const MAX_TOOL_OUTPUT_CHARS = 4000;

/** How many of the most recent tool steps keep their full output. */
export const TOOL_STEPS_KEPT = 8;

/**
 * Assistant message carrying the turn's reply text and the calls it made.
 * Returns null when the turn produced neither, since a provider rejects an
 * assistant message with empty content.
 */
export function assistantMessage(
  text: string,
  calls: RecordedToolCall[],
): { role: "assistant"; content: AssistantHistoryPart[] } | null {
  const content: AssistantHistoryPart[] = [];
  if (text) content.push({ type: "text", text });
  for (const call of calls) {
    content.push({
      type: "tool-call",
      toolCallId: call.toolCallId,
      toolName: call.toolName,
      input: boundInput(call.input),
    });
  }
  return content.length ? { role: "assistant", content } : null;
}

/** A message this module adds to the conversation. */
export type HistoryMessage =
  | { role: "assistant"; content: AssistantHistoryPart[] }
  | { role: "tool"; content: ToolHistoryPart[] };

/**
 * Assistant and tool messages for one turn, one pair per tool step, so the
 * next prompt keeps the order in which the turn read, ran and concluded.
 *
 * A step is one assistant message (its text and the calls it made) followed
 * by the tool message answering those calls. A call that a cut-off turn never
 * answered, or whose input failed the tool's schema, is dropped along with
 * its result: a provider rejects an unanswered call, and replaying an
 * unvalidated input would feed the model a call that never ran.
 */
export function turnMessages(events: TurnEvent[]): HistoryMessage[] {
  const steps = new Map<
    number,
    {
      text: string;
      calls: RecordedToolCall[];
      results: RecordedToolResult[];
    }
  >();
  for (const event of events) {
    let step = steps.get(event.step);
    if (!step) {
      step = { text: "", calls: [], results: [] };
      steps.set(event.step, step);
    }
    if (event.kind === "text") step.text += event.text;
    else if (event.kind === "call") step.calls.push(event.call);
    else step.results.push(event.result);
  }

  const messages: HistoryMessage[] = [];
  for (const step of steps.values()) {
    const answered = new Set(step.results.map((result) => result.toolCallId));
    const calls = step.calls.filter(
      (call) => answered.has(call.toolCallId) && isReplayable(call),
    );
    const asked = new Set(calls.map((call) => call.toolCallId));
    const assistant = assistantMessage(step.text, calls);
    if (assistant) messages.push(assistant);
    const tool = toolMessage(
      step.results.filter((result) => asked.has(result.toolCallId)),
    );
    if (tool) messages.push(tool);
  }
  return messages;
}

/**
 * A tool call is worth replaying only when its input reached the tool. The
 * SDK reports a schema failure as a `tool-error` whose input is the raw
 * argument text, or marks the call `invalid`; every tool here takes an object.
 */
function isReplayable(call: RecordedToolCall): boolean {
  const input: unknown = call.input;
  return (
    call.invalid !== true &&
    typeof input === "object" &&
    input !== null &&
    !Array.isArray(input)
  );
}

/**
 * Tool message answering each recorded call. Every assistant tool call needs
 * a result before the next prompt, or the provider rejects the history.
 */
export function toolMessage(
  results: RecordedToolResult[],
): { role: "tool"; content: ToolHistoryPart[] } | null {
  if (!results.length) return null;
  return {
    role: "tool",
    content: results.map((result) => ({
      type: "tool-result",
      toolCallId: result.toolCallId,
      toolName: result.toolName,
      output: result.failed
        ? { type: "error-text", value: clip(String(result.output)) }
        : { type: "json", value: bound(result.output) },
    })),
  };
}

/** A stored message, whichever module built it. */
export interface StoredMessage {
  role: string;
  content: unknown;
}

/**
 * Replace the output of every tool result older than the last `keepLast`
 * tool steps with a short note, and compact the matching old tool-call
 * inputs, so a long session keeps a bounded context.
 * Returns a new array; the caller replaces its own list.
 */
export function elideOldToolOutput<T extends StoredMessage>(
  messages: T[],
  keepLast = TOOL_STEPS_KEPT,
): T[] {
  const toolIndexes: number[] = [];
  messages.forEach((message, index) => {
    if (message.role === "tool") toolIndexes.push(index);
  });
  const keep = new Set(toolIndexes.slice(-keepLast));
  const elideCallAssistants = new Set<number>();
  for (const toolIndex of toolIndexes) {
    if (keep.has(toolIndex)) continue;
    for (let i = toolIndex - 1; i >= 0; i -= 1) {
      if (messages[i].role === "assistant") {
        elideCallAssistants.add(i);
        break;
      }
      if (messages[i].role === "tool") break;
    }
  }
  return messages.map((message, index) => {
    if (message.role === "tool") {
      if (keep.has(index)) return message;
      return {
        ...message,
        content: (message.content as ToolHistoryPart[]).map((part) => ({
          ...part,
          output:
            part.output.type === "error-text"
              ? { type: "error-text" as const, value: "[elided]" }
              : { type: "json" as const, value: { elided: "[elided]" } },
        })),
      };
    }
    if (message.role === "assistant" && elideCallAssistants.has(index)) {
      if (!Array.isArray(message.content)) return message;
      const parts = message.content as AssistantHistoryPart[];
      if (!parts.some((part) => part.type === "tool-call")) return message;
      return {
        ...message,
        content: parts.map((part) =>
          part.type === "tool-call"
            ? { ...part, input: elideInput(part.input) }
            : part,
        ),
      };
    }
    return message;
  });
}

/** Keep a string under the cap by cutting it at the cap and marking the cut. */
function clip(text: string): string {
  return text.length <= MAX_TOOL_OUTPUT_CHARS
    ? text
    : `${text.slice(0, MAX_TOOL_OUTPUT_CHARS)} [truncated]`;
}

/** Replace a large value by a preview, so one result cannot flood the context. */
function bound(value: unknown): unknown {
  const text = typeof value === "string" ? value : (JSON.stringify(value) ?? "");
  if (text.length <= MAX_TOOL_OUTPUT_CHARS) return value;
  return {
    elided: "[truncated]",
    chars: text.length,
    preview: text.slice(0, 1000),
  };
}

/** Keep a large string field under the cap, preserving the other fields. */
function boundInput(value: unknown): unknown {
  if (!value || typeof value !== "object" || Array.isArray(value)) return value;
  let changed = false;
  const out: Record<string, unknown> = {};
  for (const [key, item] of Object.entries(value)) {
    if (typeof item === "string" && item.length > MAX_TOOL_OUTPUT_CHARS) {
      changed = true;
      out[key] = clip(item);
    } else {
      out[key] = item;
    }
  }
  return changed ? out : value;
}

/** Replace an old tool-call input, keeping any path for context. */
function elideInput(value: unknown): unknown {
  if (!value || typeof value !== "object" || Array.isArray(value)) {
    return { elided: "[elided]" };
  }
  const path = (value as { path?: unknown }).path;
  return typeof path === "string"
    ? { path, elided: "[elided]" }
    : { elided: "[elided]" };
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
import * as path from "node:path";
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
import { appendHistory, createTranscript, loadTranscript } from "./transcript.ts";
import { toolCallMeta } from "./aoeMeta.ts";
import { classifyKind } from "./toolKind.ts";
import { acpFailure } from "./acpError.ts";
import { createAgentStream } from "./transport.ts";
import { DEFAULT_MODEL, pickModel } from "./model.ts";
import { shellInvocation } from "./shell.ts";
import { budgetExhausted, cutoffNotice, maxSteps } from "./stepBudget.ts";
import { EditError, applyEdit, type EditResult } from "./editTool.ts";
import {
  discoverSkills,
  readSkill,
  readUnderRoots,
  skillRoots,
  type SkillEntry,
} from "./skills.ts";
import {
  elideOldToolOutput,
  turnMessages,
  type StoredMessage,
  type TurnEvent,
} from "./history.ts";
import { serializeMutation, throwIfAborted } from "./fileQueue.ts";

interface SessionState {
  pendingPrompt: AbortController | null;
  modelId: string;
  /** Conversation history accumulated across turns within this session. */
  messages: ModelMessage[];
  /** Skills found at session start, keyed by their frontmatter name. */
  skills: Map<string, SkillEntry>;
  /** The skills catalog as a system prompt, or `null` when there are none. */
  instructions: string | null;
  /** The directories `Skill` searches, so `Read` can reach their files. */
  skillDirs: string[];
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

  const userMessage: StoredMessage = { role: "user", content: userText };
  session.messages.push(userMessage as unknown as ModelMessage);

  const tools = buildTools(params.sessionId, client, session, abortSignal);
  const committed: StoredMessage[] = [];
  let turnPersisted = false;
  const persistTurn = async () => {
    if (turnPersisted) return;
    turnPersisted = true;
    const artifactDir = process.env.AOE_ARTIFACT_DIR;
    if (!artifactDir) return;
    try {
      const records = committed.length
        ? [userMessage, ...committed]
        : [{ ...userMessage, complete: true }];
      await appendHistory(
        artifactDir,
        params.sessionId,
        records as unknown as ModelMessage[],
      );
    } catch (err) {
      process.stderr.write(`[aoe-agent] transcript persist failed: ${err}\n`);
    }
  };

  try {
    const model = pickModel(session.modelId);
    const stepBudget = maxSteps();
    const result = streamText({
      model,
      // A system message is not a valid entry in `messages`, so the catalog
      // goes here.
      instructions: session.instructions ?? undefined,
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

    let finishReason: FinishReason | undefined;
    let stoppedBy: StoppedBy | undefined;
    const turnEvents: TurnEvent[] = [];
    // The SDK names each model call's boundary, so a step's calls stay with
    // the step that made them instead of leaking into the next one.
    let step = 0;
    let historyCommitted = false;
    const commitHistory = () => {
      if (historyCommitted) return;
      historyCommitted = true;
      // Keep the turn's tool calls and their results in the history, so a
      // follow-up prompt builds on what this session read, ran and edited
      // instead of re-exploring the repository. One message pair per tool
      // step keeps the order the turn took them in. A cancelled or failed
      // turn still keeps the calls and results it completed; unanswered
      // calls are dropped.
      for (const message of turnMessages(turnEvents)) {
        session.messages.push(message as unknown as ModelMessage);
        committed.push(message as unknown as StoredMessage);
      }
      session.messages = elideOldToolOutput(
        session.messages as unknown as StoredMessage[],
      ) as unknown as ModelMessage[];
    };

    try {
      for await (const part of result.fullStream) {
        if (abortSignal.aborted) break;
        switch (part.type) {
          case "start-step": {
            step += 1;
            break;
          }
          case "text-delta": {
            const delta =
              (part as { text?: string }).text ??
              (part as { textDelta?: string }).textDelta ??
              "";
            if (!delta) break;
            turnEvents.push({ kind: "text", step, text: delta });
            await update({
              sessionUpdate: "agent_message_chunk",
              content: { type: "text", text: delta },
            });
            break;
          }
          case "tool-call": {
            const name = part.toolName;
            turnEvents.push({
              kind: "call",
              step,
              call: {
                toolCallId: part.toolCallId,
                toolName: name,
                input: part.input,
                invalid:
                  (part as { invalid?: boolean }).invalid === true
                    ? true
                    : undefined,
              },
            });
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
            turnEvents.push({
              kind: "result",
              step,
              result: {
                toolCallId: part.toolCallId,
                toolName: part.toolName,
                output: part.type === "tool-error" ? part.error : part.output,
                failed,
              },
            });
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
    } finally {
      // A later stream error must not drop the tool calls that already ran,
      // and a failed or cancelled turn must reach the transcript before the
      // next load, or a resume loses that turn's context.
      commitHistory();
      await persistTurn();
    }

    if (abortSignal.aborted) {
      return { stopReason: "cancelled" };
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
    await persistTurn();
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
 * Issue one ACP request, naming the method and the daemon's reason on
 * failure. Throwing keeps the tool result an 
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

### Core Architecture Module: `acp-worker/aoe-agent/src/skills.ts`
```
/**
 * Agent Skills discovery for the bundled adapter.
 *
 * `Read` reaches the session worktree only, because AoE scopes its ACP `fs/*`
 * requests there, and skills live under `~/.agents/skills`. So the adapter
 * reads them itself from disk and hands the model a catalog plus a `Skill`
 * tool. Kept free of ACP so the logic is testable on its own.
 */

import * as fs from "node:fs";
import * as os from "node:os";
import * as path from "node:path";

/** Reject a `SKILL.md` larger than this before parsing, as AoE does. */
export const MAX_SKILL_MD_BYTES = 1024 * 1024;

/** The `Skill` tool returns at most this much of a skill's body. */
export const MAX_INSTRUCTIONS_BYTES = 64 * 1024;

/** One discoverable skill: its frontmatter identity and its `SKILL.md`. */
export interface SkillEntry {
  name: string;
  description: string;
  /** Absolute path of the `SKILL.md` file. */
  path: string;
  /** The root this skill was discovered under, for containment checks. */
  root: string;
}

/** The roots to scan: `$AOE_AGENT_SKILLS_DIR` split on `:`, else `~/.agents/skills`. */
export function skillRoots(env: NodeJS.ProcessEnv): string[] {
  const configured = env.AOE_AGENT_SKILLS_DIR;
  if (configured !== undefined) {
    const roots = configured
      .split(":")
      .map((root) => root.trim())
      .filter((root) => root.length > 0);
    if (roots.length > 0) return roots;
  }
  return [path.join(os.homedir(), ".agents", "skills")];
}

/**
 * Find the skills in `roots`: each child directory's `SKILL.md`, listed under
 * its frontmatter `name` rather than its directory name. A missing root, an
 * unreadable or oversized file, or a file without a usable frontmatter `name`
 * is skipped, never thrown.
 */
export function discoverSkills(roots: string[]): SkillEntry[] {
  const found: SkillEntry[] = [];
  for (const root of roots) {
    let children: fs.Dirent[];
    try {
      children = fs.readdirSync(root, { withFileTypes: true });
    } catch {
      continue;
    }
    for (const child of children) {
      if (child.name.startsWith(".") || !child.isDirectory()) continue;
      const file = path.join(root, child.name, "SKILL.md");
      const content = readContained(file, root);
      if (content === null) continue;
      const parsed = parseFrontmatter(content);
      if (!parsed || parsed.name.length === 0) continue;
      found.push({
        name: parsed.name,
        description: parsed.description,
        path: file,
        root: path.resolve(root),
      });
    }
  }
  return found;
}

/**
 * The skill's instructions: the document body, without the frontmatter block.
 * The raw file is returned when the frontmatter cannot be split, a long body is
 * cut at `MAX_INSTRUCTIONS_BYTES` with a trailing note, and `null` means the
 * file could not be read.
 */
export function readSkill(entry: SkillEntry): string | null {
  const content = readContained(entry.path, entry.root);
  if (content === null) return null;
  const body = splitFrontmatter(content)?.body ?? content;
  if (Buffer.byteLength(body, "utf8") <= MAX_INSTRUCTIONS_BYTES) return body;
  const bytes = Buffer.from(body, "utf8");
  // Back up over a continuation byte so no character is cut in half.
  let end = MAX_INSTRUCTIONS_BYTES;
  while (end > 0 && (bytes[end] & 0xc0) === 0x80) end -= 1;
  const kept = bytes.subarray(0, end).toString("utf8");
  return `${kept}\n\n[instructions truncated at ${MAX_INSTRUCTIONS_BYTES} bytes]`;
}

/**
 * Read a file that lives under one of `roots`, or `null` when it is outside
 * them or unreadable. The ACP `fs/*` requests are scoped to the session
 * worktree, so a skill's own `references/` files are reachable only this way.
 */
export function readUnderRoots(roots: string[], file: string): string | null {
  const target = path.resolve(file);
  let realTarget: string;
  try {
    realTarget = fs.realpathSync(target);
  } catch {
    return null;
  }
  for (const root of roots) {
    let realRoot: string;
    try {
      realRoot = fs.realpathSync(path.resolve(root));
    } catch {
      continue;
    }
    const relative = path.relative(realRoot, realTarget);
    if (
      relative.length > 0 &&
      !relative.startsWith("..") &&
      !path.isAbsolute(relative)
    ) {
      return readCapped(realTarget);
    }
  }
  return null;
}

/** Read `file` only when its resolved target is inside `root`. */
function readContained(file: string, root: string): string | null {
  return readUnderRoots([root], file);
}

interface Frontmatter {
  name: string;
  description: string;
}

/**
 * Split `SKILL.md` into its frontmatter and its body. The opening `---` must be
 * on line 1 and a closing `---` line must follow; a byte order mark and CRLF
 * endings are tolerated.
 */
function splitFrontmatter(
  content: string,
): { frontmatter: string; body: string } | null {
  const text = content.startsWith("\uFEFF") ? content.slice(1) : content;
  // CRLF files otherwise leave a `\r` on every value.
  const lines = text.replaceAll("\r\n", "\n").split("\n");
  if (lines.length === 0 || lines[0].trimEnd() !== "---") return null;
  for (let i = 1; i < lines.length; i += 1) {
    if (lines[i].trimEnd() !== "---") continue;
    return {
      frontmatter: lines.slice(1, i).join("\n"),
      body: lines.slice(i + 1).join("\n"),
    };
  }
  return null;
}

/**
 * Read the top-level `name` and `description` scalars without a YAML parser.
 * Quoted values lose their quotes, a plain value joins its continuation lines
 * with spaces, block scalars keep their lines, and unknown keys are ignored.
 */
function parseFrontmatter(content: string): Frontmatter | null {
  const split = splitFrontmatter(content);
  if (!split) return null;
  const lines = split.frontmatter.split("\n");
  const values = new Map<string, string>();
  for (let i = 0; i < lines.length; i += 1) {
    const match = /^([A-Za-z0-9_-]+)[ \t]*:(.*)$/.exec(lines[i]);
    if (!match) continue;
    const key = match[1];
    // Only the two scalars the catalog needs; a nested block is not a value.
    if (key !== "name" && key !== "description") continue;
    const raw: string[] = [match[2]];
    const blockScalar = /^[>|]/.test(match[2].trim());
    while (i + 1 < lines.length) {
      const next = lines[i + 1];
      const indented = /^[ \t]+\S/.test(next);
      if (indented || (blockScalar && next.trim().length === 0)) {
        raw.push(lines[(i += 1)]);
        continue;
      }
      break;
    }
    const value = parseScalar(raw);
    if (value !== null && !values.has(key)) values.set(key, value);
  }
  const name = values.get("name") ?? "";
  return { name, description: values.get("description") ?? "" };
}

/**
 * One scalar from a `key:` remainder plus its indented continuation lines.
 * Returns `null` when the value is absent.
 */
function parseScalar(raw: string[]): string | null {
  const first = raw[0].trim();
  if (first.startsWith('"') || first.startsWith("'")) {
    const quote = first[0];
    const joined = [first.slice(1), ...raw.slice(1).map((line) => line.trim())].join(
      " ",
    );
    const inner = unquote(joined, quote);
    return quote === '"' ? unescapeDouble(inner) : inner.replaceAll("''", "'");
  }
  // A block scalar (`>` folded, `|` literal, optionally chomped) keeps every
  // line: a description written over several lines is one value.
  if (first.startsWith(">") || first.startsWith("|")) {
    const folded = first.startsWith(">");
    const lines = raw.slice(1).map((line) => line.trim());
    let start = 0;
    let end = lines.length;
    while (start < end && lines[start].length === 0) start += 1;
    while (end > start && lines[end - 1].length === 0) end -= 1;
    const trimmed = lines.slice(start, end);
    const text = folded
      ? trimmed
          .reduce<string[]>((kept, line) => {
            if (line.length > 0) kept.push(line);
            else if (kept.length > 0) kept[kept.length - 1] += "\n";
            return kept;
          }, [])
          .join(" ")
      : trimmed.join("\n");
    return text.trim().length === 0 ? null : text.trim();
  }
  // A plain value joins its continuation lines with spaces.
  const parts: string[] = [];
  for (const line of raw) {
    const text = line.trim();
    if (text.length === 0 || text.startsWith("#")) continue;
    const value = stripComment(text);
    if (value.length > 0) parts.push(value);
  }
  return parts.length === 0 ? null : parts.join(" ");
}

/** Drop a trailing ` # comment` from a plain YAML value; a quoted one keeps it. */
function stripComment(value: string): string {
  const index = value.search(/[ \t]#/);
  return index === -1 ? value : value.slice(0, index).trimEnd();
}

/** The text before the closing quote, honoring backslash escapes when `"`. */
function unquote(value: string, quote: string): string {
  for (let i = 0; i < value.length; i += 1) {
    if (quote === '"' && value[i] === "\\") {
      i += 1;
      continue;
    }
    if (value[i] === quote) {
      // A doubled single quote is an escaped quote, not the closing one.
      if (quote === "'" && value[i + 1] === "'") {
        i += 1;
        continue;
      }
      return value.slice(0, i);
    }
  }
  return value.trimEnd();
}

/** Decode `\\n`, `\\t`, `\\"` and `\\\\` in one pass, so `\\\\n` stays a
 * backslash and an `n`. */
function unescapeDouble(value: string): string {
  return value.replace(/\\([\\"nt])/g, (_match, char: string) => {
    if (char === "n") return "\n";
    if (char === "t") return "\t";
    return char;
  });
}

/**
 * Read a regular UTF-8 file, or `null` when it is missing, not a plain file
 * (a symlink to a device or pipe must not be read) or over the byte cap. The
 * read is bounded, so a file that grows cannot exceed the cap.
 */
function readCapped(file: string): string | null {
  let fd: number;
  try {
    // Non-blocking, so opening a FIFO cannot stall discovery.
    fd = fs.openSync(file, fs.constants.O_RDONLY | fs.constants.O_NONBLOCK);
  } catch {
    return null;
  }
  try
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


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #7516** (2026-12-20): **Voice mode sends words the user had not finished after a suspend**
  *Symptoms*: ### What happened?  In `VoiceMode.tsx`, `heard` keeps provisional words after a suspend. If recognition then ends without a new result, `onend` promotes them to final and auto-send, on by default, submits them. Expected: only words the engine finalized are sent.  Also: a queued command removed before its POST returns is lost, so the panel waits forever.  Add a test for each. Follow-up to #6874.  ### aoe version and OS  main, any. Found by source inspection.  _Note: this issue was drafted by Claude Opus 5.5 via back-and-forth with @njbrake. The reasoning and decisions are his; the prose is Claude's._
  **Post-Mortem & Fix Analysis**:
  > <!-- coderabbit-ai-generated:v1 -->  <!-- This is an auto-generated issue plan by CodeRabbit --> <details> <summary>🔗 Related PRs</summary> <dl> <dd> <br>  agent-of-empires/agent-of-empires#6874 - feat(web): add a hands-free voice mode to structured sessions [merged] </dd> </dl> </details>  --- <details> <summary>📝 Issue Planner</summary> <dl> <dd> <br>  <sub>Check the box below or use the `@coderabbitai plan` command to generate an implementation plan and prompts that you can use with your favorite coding assistant.</sub>  - [ ] <!-- {"checkboxId":"8d4f2b9c-3e1a-4f7c-a9b2-d5e8f1c4a7b9"} --> Create Plan </dd> </dl> </details>   --- <details> <summary> 🧪 Issue enrichment is currently in open beta.</summary> <dl> <dd> <br>   You can configure auto-planning by selecting labels in the issue_enrichment configuration.  To disable automatic issue enrichment, add the following to your `.coderabbit.yaml`: ```yaml issue_enrichment:   auto_enrich:     enabled: false ``` </dd> </dl> </details> 

- **Issue #7503** (2026-12-20): **aoe worktree cleanup --force removes the checkouts of live multi-repo sessions**
  *Symptoms*: ### What happened?  In a repository that a multi-repo session uses, `aoe worktree cleanup` lists that session's checkout under "Orphaned Worktrees (worktree exists but no session)". With `--force`, answering `y` removes it, uncommitted changes included. The session stays and has lost that repository. Commits and the branch remain.  Cause: a multi-repo session's `project_path` is the workspace directory, and its checkouts are one level below. `find_orphaned_worktrees` (`src/session/orphans.rs`) collects only `project_path`, and the recheck in `remove_confirmed_worktrees` (`src/cli/worktree.rs`) asks whether `project_path` is inside the checkout, not the reverse. Neither reads `workspace_info`.  Expected: every checkout in `workspace_info.repos` counts as used, in both places.  ### aoe version and OS  main, any OS. Found by source inspection, not reproduced.  ### AI usage  _Note: this issue was drafted by Claude Opus 5.5 via back-and-forth with @njbrake. The reasoning and decisions are his; the prose is Claude's._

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

### Incident Patch 1: `f682c35c` (2026-12-20)
**Commit Message**: fix(session): recover restored tmux name collisions (#7459)

* fix(session): recover restored tmux name collisions

Refs #7458

* fix(session): refuse busy or vanished restored shells

* fix(session): recover lost move-aside receipts

Keep the planned tmux name visible and accept replay only for the
same observed shell. Preserve existing overlays and shell-backed rows.

* test: quote restored shell child cleanup on macOS

* fix(recovery): verify restored-shell admission and fixtures

- Bind ready panes to their observed tmux server and refuse ambiguous row IDs.
- Use a deterministic shell fixture and assert refusal against the exact session.

* fix(recovery): harden restored-shell receipts

Reject ambiguous ownership and publish the refreshed pane projection before acknowledging a move.

* fix(recovery): guard the restored-shell destination

* fix(recovery): account for live threads during shell admission

* fix(recovery): expose required APIs across the core crate

* fix(recovery): refuse shells with session jobs or command-error hooks

* fix(session): resume automatically after preserving an idle restored shell

* fix(tmux): inspect restored panes without firing display hooks

* 

**File**: `aoe-daemon-client/src/error.rs` (modified, +5/-0)
```diff
@@ -48,6 +48,7 @@ pub enum ApiErrorCode {
     /// A structured session's worker did not come up, or was lost.
     WorkerNotReady,
     LaunchIndeterminate,
+    RestoredShellCollision,
     ManagedResumeRefused(ManagedResumeCause),
     StartFailed,
     SandboxLoginRequired,
@@ -212,6 +213,7 @@ impl ApiErrorCode {
             Self::ResumeFailed => "resume_failed",
             Self::WorkerNotReady => "worker_not_ready",
             Self::LaunchIndeterminate => "launch_indeterminate",
+            Self::RestoredShellCollision => "restored_shell_collision",
             Self::ManagedResumeRefused(_) => "managed_resume_refused",
             Self::SandboxLoginRequired => "sandbox_login_required",
             Self::SandboxLoginUnsupported => "sandbox_login_unsupported",
@@ -332,6 +334,7 @@ impl ApiErrorCode {
             | Self::PinNamespaceBusy
             | Self::ResumeFailed
             | Self::LaunchIndeterminate
+            | Self::RestoredShellCollision
             | Self::ManagedResumeRefused(_)
             | Self::SandboxMigrationDeferred
             | Self::PurgeFailed
@@ -514,6 +517,7 @@ impl ApiErrorCode {
             b"resume_failed" => Self::ResumeFailed,
             b"worker_not_ready" => Self::WorkerNotReady,
             b"launch_indeterminate" => Self::LaunchIndeterminate,
+            b"restored_shell_collision" => Self::RestoredShellCollision,
             b"managed_resume_refused" => Self::ManagedResumeRefused(managed_resume_cause(headers)),
             b"no_revive" => Self::NoRevive,
             b"creation_trust_changed" => Self::CreationTrustChanged,
@@ -949,6 +953,7 @@ mod tests {
             WorkerNotReady,
             ManagedResumeRefused(ManagedResumeCause::ExecutionContextUnattested),
             LaunchIndeterminate,
+            RestoredShellCollision,
             NoRevive,
             CreationTrustChanged,
             CreationCancelled,
```

**File**: `aoe-daemon-client/src/lib.rs` (modified, +2/-0)
```diff
@@ -202,6 +202,8 @@ fn daemon_status_message(status: StatusCode, code: Option<ApiErrorCode>, body: &
             "Agent hook paths have not been approved; run `aoe hooks approve` on the Daemon host before launching".into(),
         Some(ApiErrorCode::LaunchIndeterminate) =>
             "Launch or readiness could not be verified. Check canonical state before retrying.".into(),
+        Some(ApiErrorCode::RestoredShellCollision) =>
+            "AoE cannot safely move the existing tmux pane. Inspect it before choosing Restart, which can discard work.".into(),
         Some(ApiErrorCode::SmartRenameSkipped) => {
             "Auto-name is unavailable for this session; check its repository and tool configuration"
                 .into()
```

**File**: `docs/api.md` (modified, +15/-0)
```diff
@@ -1466,6 +1466,7 @@ Before delivery, the HTTP endpoint removes bracketed-paste delimiters and remain
 | `404` | `{"error": "not_found"}` | No session with that id |
 | `409` | `{"error": "session_not_running"}` | Session exists but the tmux pane is gone |
 | `409` | `{"error": "resume_failed", "message": "...", "resume_session_id": "..."}` | Auto-revive tried to resume a stored conversation, but the pane exited during the probe. The ID and failure marker are preserved in this call; the next default revival can start fresh. |
+| `409` | `{"error": "restored_shell_collision", "message": "..."}` | Automatic recovery could not safely free the managed tmux name. No input was sent. |
 | `409` | `{"error": "session_transient", "status": "..."}` | Session is mid-lifecycle and cannot accept input yet |
 | `409` | `{"error": "input_line_busy", "message": "..."}` | Claude Code's or Antigravity CLI's input box held text a person typed and had not sent for the whole 3 s wait, so nothing was typed. See below. |
 | `409` | `{"error": "agent_blocked", "message": "..."}` | The agent's plugin integration declares a blocked marker and its screen matched one, so nothing was typed. Answer the dialog in the terminal, then send the prompt. |
@@ -1510,6 +1511,20 @@ curl -sS -X POST \
   "http://localhost:8080/api/sessions/abc123/send"
 ```
 
+### Restored shells on Start, Ensure Agent and Send
+
+With tmux 3.4 or later, the Daemon can rename a detached session whose only
+pane has a shell in the foreground, then continue normal conversation resume
+and readiness checks. The shell keeps its process, background jobs and scrollback.
+Send with `revive: false` does not request recovery.
+
+Sandboxed sessions are excluded. An idle host shell cannot prove that the
+agent inside a running container exited. Launching again could start a second
+agent in the same container.
+
+On `409` with `aoe-error-code: restored_shell_collision`, ask the user to
+inspect the pane before choosing Restart. Never restart automatically.
+
 ## GET /api/sessions/{id}/output
 
 Snapshot of the session's tmux pane. Use this after `send` to read
```

**File**: `docs/guides/live-mode.md` (modified, +9/-0)
```diff
@@ -37,6 +37,15 @@ that same agent without restarting it. The status bar shows **Pinned**:
 the preview and input stay on that one pane, even in a split window.
 Agent clipboard writes are not forwarded until you leave pinned Live Send.
 
+If tmux restores a shell in place of the agent, **Open**, **Start**, and
+**Send** can recover automatically on tmux 3.4 or later. When the shell owns
+the foreground of the only pane and no client is attached, AoE can rename
+the tmux session and resume the agent. Background helpers keep running.
+[Sandboxed sessions are excluded](../api.md#restored-shells-on-start-ensure-agent-and-send).
+Find the preserved shell with `tmux list-sessions` on the
+same socket under `restored-shell-<server-pid>-<shell-pid>`. If AoE refuses,
+inspect the pane before choosing **Restart**. Restart can discard work in it.
+
 Mouse input is forwarded when the pane on screen is a full-screen app that asked for it, so clicks, drags, and the wheel reach tools like lazygit and yazi, and an agent that tracks the pointer receives hover motion. Hold `Shift` to bypass forwarding and use AoE's own selection and copy.
 
 Links in the preview are underlined, and a plain click opens one in your browser, ahead of that forwarding, whenever the preview is on screen. Both a marked-up hyperlink and a bare URL count. Only web links open unless you allow more with [`preview_link_prefixes`](configuration.md#session): with `vscode://file/` allowed, a marked-up hyperlink to `vscode://file/<absolute path>` (optionally `:line` or `:line:column`) opens that file in VS Code. Resting the pointer on one shows its target in the status bar, which is worth a glance: a link's visible text is chosen by whatever is running in the pane. AoE also passes the link to your terminal, so hovering highlights it and your terminal's own gesture still works (and emulators that claim shifted clicks, such as WezTerm and iTerm2, take those before AoE sees them).
```

**File**: `src/process/linux.rs` (modified, +34/-6)
```diff
@@ -2575,8 +2575,7 @@ pub(super) fn runner_group_executing(group: u32) -> anyhow::Result<bool> {
                 use std::os::unix::fs::MetadataExt as _;
                 let owner = entry.metadata().ok().map(|metadata| metadata.uid());
                 if foreign_process_permission_error(&error, owner, unsafe { libc::geteuid() }) {
-                    // Unreadable stat (hidepid): getpgid needs no /proc access. State is
-                    // unknown, so a member counts as executing.
+                    // With hidepid, conservatively count members whose state is unknown.
                     if u32::try_from(unsafe { libc::getpgid(pid as i32) }).ok() == Some(group) {
                         return Ok(true);
                     }
@@ -2585,16 +2584,28 @@ pub(super) fn runner_group_executing(group: u32) -> anyhow::Result<bool> {
                 return Err(error).context("runner group census unavailable");
             }
         };
-        let mut fields = stat_fields(&bytes[..size])?;
-        let state = fields.next().context("missing process state")?;
-        let process_group = parse_process_group(fields.nth(1).context("missing process group")?)?;
-        if process_group == Some(group) && state != "Z" {
+        if stat_group_executing(&bytes[..size], group)? {
             return Ok(true);
         }
     }
     Ok(false)
 }
 
+fn stat_group_executing(stat: &[u8], group: u32) -> anyhow::Result<bool> {
+    let mut fields = stat_fields(stat)?;
+    let state = fields.next().context("missing process state")?;
+    let pgid = fields.nth(1).context("missing process group")?;
+    if parse_process_group(pgid)? != Some(group) {
+        return Ok(false);
+    }
+    if state != "Z" {
+        return Ok(true);
+    }
+    // /proc lists thread-group leaders. The leader can exit before its threads.
+    let threads: u32 = fields.nth(14).context("missing thread count")?.parse()?;
+    Ok(threads > 1)
+}
+
 pub(super) fn launched_process_matches(
     pid: u32,
     entry: &str,
@@ -3136,6 +3147,12 @@ pub(super) fn boot_id() -> Option<String> {
         .filter(|s| !s.is_empty())
 }
 
+pub(super) fn shell_leads_foreground_session(pid: u32) -> anyhow::Result<bool> {
+    let stat = fs::read(format!("/proc/{pid}/stat"))?;
+    let sid = stat_fields(&stat)?.nth(3).context("missing session ID")?;
+    Ok(parse_process_group(sid)? == Some(pid) && stat_foreground_group(&stat)? == Some(pid))
+}
+
 pub(super) fn foreground_group_leader(pane_pid: u32) -> anyhow::Result<Option<u32>> {
     let stat = match fs::read(format!("/proc/{pane_pid}/stat")) {
         Ok(stat) => stat,
@@ -3396,6 +3413,17 @@ mod tests {
         assert!(stat_executing(b"7 aoe").is_err());
     }
 
+    #[test]
+    fn process_group_counts_threads_behind_a_zombie_leader() {
+        for (threads, executing) in [(1, false), (2, true)] {
+            let stat = format!("7 (leader) Z 1 7 6 0 -1 0 0 0 0 0 0 0 0 0 0 0 {threads}");
+            assert_eq!(stat_group_executing(stat.as_bytes(), 7).unwrap(), executing);
+            assert!(!stat_group_executing(stat.as_bytes(), 6).unwrap());
+        }
+        assert!(stat_group_executing(b"7 (leader) Z 1 7 6", 7).is_err());
+        assert!(stat_group_executing(b"8 (job) T 7 8 7", 8).unwrap());
+    }
+
     #[test]
     fn process_group_field_tolerates_a_process_mid_exit() {
         assert_eq!(parse_process_group("-1").unwrap(), None);
```

**File**: `src/process/macos.rs` (modified, +5/-0)
```diff
@@ -2212,6 +2212,11 @@ pub(super) fn process_parent(pid: u32) -> anyhow::Result<Option<u32>> {
     Ok(process_membership(pid)?.map(|info| info.pbi_ppid))
 }
 
+pub(super) fn shell_leads_foreground_session(pid: u32) -> anyhow::Result<bool> {
+    let shell = nix::unistd::Pid::from_raw(pid as i32);
+    Ok(foreground_group_leader(pid)? == Some(pid) && nix::unistd::getsid(Some(shell))? == shell)
+}
+
 pub(super) fn foreground_group_leader(pane_pid: u32) -> anyhow::Result<Option<u32>> {
     let Some(info) = process_membership(pane_pid)? else {
         return Ok(None);
```

**File**: `src/process/mod.rs` (modified, +14/-1)
```diff
@@ -2860,7 +2860,7 @@ pub fn parent_and_argv0(pid: u32) -> Option<(u32, String)> {
 
 /// Read the controlling terminal's foreground group ID, which is its leader's PID.
 /// A group can outlive its leader; callers needing a live process must verify it.
-pub(crate) fn foreground_group_leader(pane_pid: u32) -> anyhow::Result<Option<u32>> {
+pub fn foreground_group_leader(pane_pid: u32) -> anyhow::Result<Option<u32>> {
     #[cfg(any(target_os = "linux", target_os = "macos"))]
     {
         platform::foreground_group_leader(pane_pid)
@@ -2872,6 +2872,19 @@ pub(crate) fn foreground_group_leader(pane_pid: u32) -> anyhow::Result<Option<u3
     }
 }
 
+/// Check that the shell leads both the session and the terminal's foreground group.
+pub fn shell_leads_foreground_session(pid: u32) -> anyhow::Result<bool> {
+    #[cfg(any(target_os = "linux", target_os = "macos"))]
+    {
+        platform::shell_leads_foreground_session(pid)
+    }
+    #[cfg(not(any(target_os = "linux", target_os = "macos")))]
+    {
+        let _ = pid;
+        Ok(false)
+    }
+}
+
 /// Read Linux's executable file identity, independent of the process's birth.
 /// On macOS the birth identity already changes across exec.
 pub(crate) fn foreground_image_identity(pid: u32) -> anyhow::Result<Option<String>> {
```

**File**: `src/server/api/sessions/ensure.rs` (modified, +95/-12)
```diff
@@ -191,6 +191,56 @@ pub async fn ensure_tool(
     )
 }
 
+#[derive(Debug, thiserror::Error)]
+#[error("AoE could not safely move the shell occupying the agent pane. Inspect it first. Use Restart only if you intend to replace it.")]
+pub(super) struct RestoredShellCollision;
+
+fn unique_shell_row_identity(state: &AppState, row: &Instance) -> anyhow::Result<bool> {
+    let short = crate::util::truncate_id(&row.id, 8);
+    let loaded = crate::server::reload::load_all_profiles(&state.file_watch)?;
+    let mut matches = loaded
+        .instances
+        .iter()
+        .filter(|peer| crate::util::truncate_id(&peer.id, 8) == short);
+    Ok(matches
+        .next()
+        .is_some_and(|peer| peer.id == row.id && peer.source_profile == row.source_profile)
+        && matches.next().is_none())
+}
+
+/// Called under the session title and lifecycle locks, before reserving a launch.
+pub(super) fn move_restored_shell_aside(
+    row: &Instance,
+    state: &AppState,
+    pane: &crate::daemon::LegacyToolObservation,
+) -> anyhow::Result<bool> {
+    if row.is_structured()
+        || row.is_sandboxed()
+        || row.terminal_handoff.is_some()
+        || row.unproven_native_birth_generation.is_some()
+        || !row.terminal_launch_resolves_command()
+        || row.expects_shell()
+        || !row.launches_agent_itself()
+    {
+        return Ok(false);
+    }
+    let name = crate::tmux::unique_agent_session_name(&row.id)?
+        .ok_or(crate::session::LaunchIndeterminateCause::OwnershipUnproven)?;
+    let Some(shell) =
+        crate::tmux::utils::RestoredShell::observe(&name).map_err(|_| RestoredShellCollision)?
+    else {
+        return Ok(false);
+    };
+    anyhow::ensure!(
+        shell.observation() == pane && unique_shell_row_identity(state, row)?,
+        RestoredShellCollision
+    );
+    shell
+        .move_aside(&name, &shell.destination())
+        .map_err(|_| RestoredShellCollision)?;
+    Ok(true)
+}
+
 pub async fn ensure_session(
     State(state): State<Arc<AppState>>,
     Path(id): Path<String>,
@@ -210,7 +260,7 @@ pub async fn ensure_session(
 }
 
 pub(crate) fn ready_agent_session(instance: &Instance) -> anyhow::Result<Option<String>> {
-    agent_pane_in(instance, true, |name, _, _| name.to_owned())
+    agent_pane_in(instance, None, true, |name, _, _| name.to_owned())
 }
 
 /// Like [`ready_agent_session`] but never trusts a hook status file: an agent
@@ -219,33 +269,57 @@ pub(crate) fn ready_agent_session(instance: &Instance) -> anyhow::Result<Option<
 pub(crate) fn ready_agent_session_for_automatic_input(
     instance: &Instance,
 ) -> anyhow::Result<Option<String>> {
-    agent_pane_in(instance, false, |name, _, _| name.to_owned())
+    agent_pane_in(instance, None, false, |name, _, _| name.to_owned())
 }
 
 /// [`ready_agent_session_for_automatic_input`], as the `#{pane_id}` the check
 /// saw, so a later capture and send address that pane and no other.
 pub(crate) fn ready_agent_pane_for_automatic_input(
     instance: &Instance,
 ) -> anyhow::Result<Option<String>> {
-    agent_pane_in(instance, false, |_, pane, _| pane.pane_id.clone())
+    agent_pane_in(instance, None, false, |_, pane, _| pane.pane_id.clone())
+}
+
+pub(super) fn captured_agent_ready(
+    instance: &Instance,
+    pane: &crate::daemon::LegacyToolObservation,
+    trust_hook_status: bool,
+) -> anyhow::Result<bool> {
+    Ok(agent_pane_in(instance, Some(pane), trust_hook_status, |_, _, _| ())?.is_some())
 }
 
 fn agent_pane_in<T>(
     instance: &Instance,
+    expected: Option<&crate::daemon::LegacyToolObservation>,
     trust_hook_status: bool,
     ready: impl FnOnce(&str, &crate::tmux::PaneMetadata, bool) -> T,
 ) -> anyhow::Result<Option<T>> {
     anyhow::ensure!(
         instance.terminal_handoff.is_none(),
         crate::session::LaunchIndeterminateCause::OwnershipUnproven
     );
-    let panes = crate::tmux::batch_pane_metadata()?;
-    let Some((name, pane)) =
-        crate::tmux::agent_pane_metadata_in(&panes, &instance.id, &instance.title)?
-    else {
+    let Some(name) = crate::tmux::unique_agent_session_name(&instance.id)? else {
         return Ok(None);
     };
-    if !instance.pane_is_ready(pane, trust_hook_status)? {
+    let deadline = crate::tmux::TmuxCommandDeadline::new();
+    let pane = match expected {
+        Some(target) => {
+            crate::tmux::agent_pane_metadata_on_server(&name, &target.server, &deadline)?
+        }
+        None => crate::tmux::agent_pane_metadata_by_name(&name, &deadline)?,
+    };
+    let Some(pane) = pane else {
+        return Ok(None);
+    };
+    if crate::tmux::SessionKind::of(&name, pane.session_kind.as_deref())
+        != Some(crate::tmux::SessionKind::Agent)
+        || expected.is_some_and(|target| {
+            pane.session_id != target.identity.session_id
+                || pane.pane_id != target.identity.pane_id
+                || pane.pane_pid != target.identity.pane_pid
+        })
+        || !instance.pan
```

---

### Incident Patch 2: `0221d23f` (2026-12-20)
**Commit Message**: fix(plugins): let a plugin page's web links open the browser (#7557)

* fix(plugins): let a plugin page's web links open the browser

Safari does not carry a click over a MessagePort, so `openUrl` from a plugin
page was blocked there and the dashboard showed a toast. A page whose plugin
declares `browser_open` now gets `allow-popups` and
`allow-popups-to-escape-sandbox`, in its frame and its policy, and
`webLinks: true` in `context`, so a plain link is the user's own click.

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

* docs(plugin-api): open a session in a new tab with a page's own link

Safari always blocks the tab `openSession` opens with `newTab`.

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

* fix(web): open a plugin page anew when its link permission changes

An approved update can add or drop `browser_open` while the page is open,
and a frame's sandbox applies only to its next document. The error bar test's
mocked page gets the `capabilities` list the Daemon always sends.

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

* fix(web): close a plugin page's session menu when its frame goes

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

* fix(web): let an

**File**: `.github/workflows/tests.yml` (modified, +9/-7)
```diff
@@ -781,22 +781,24 @@ jobs:
       - name: Validate coverage matrix
         working-directory: web
         run: node tests/validate-coverage-matrix.mjs
-      # The Playwright browser cache (~150MB chromium) is keyed on the
-      # web/package-lock.json hash so it invalidates when @playwright/test
-      # bumps. --with-deps is omitted: the ubuntu-latest runner image
-      # already ships the apt packages Chromium needs.
+      # Keyed on the web/package-lock.json hash so it invalidates when
+      # @playwright/test bumps. Firefox and WebKit run plugin-page-links.spec.ts
+      # only; their apt packages are not in the cache, Chromium's are in the image.
       - name: Cache Playwright browsers
         id: playwright-cache
         uses: actions/cache@v6.1.0
         with:
           path: ~/.cache/ms-playwright
-          key: playwright-${{ runner.os }}-${{ hashFiles('web/package-lock.json') }}
+          key: playwright-engines-${{ runner.os }}-${{ hashFiles('web/package-lock.json') }}
           restore-keys: |
-            playwright-${{ runner.os }}-
+            playwright-engines-${{ runner.os }}-
       - name: Install Playwright browsers
         if: steps.playwright-cache.outputs.cache-hit != 'true'
         working-directory: web
-        run: npx playwright install chromium
+        run: npx playwright install chromium firefox webkit
+      - name: Install Firefox and WebKit system packages
+        working-directory: web
+        run: npx playwright install-deps firefox webkit
       - name: Run Playwright (mocked) with coverage
         working-directory: web
         env:
```

**File**: `docs/adr/0005-plugin-pages-for-the-session-board.md` (modified, +3/-2)
```diff
@@ -6,13 +6,14 @@ Issue #3446 settled on a plugin-first Board, and the read-only `kanban-lite` pro
 
 ## Loading and confinement
 
-- The frame is `sandbox="allow-scripts allow-downloads"` and nothing else: no `allow-same-origin`, so the document has an opaque origin with no access to the dashboard's storage, cookies or token; no `allow-forms`, `allow-popups` or `allow-top-navigation`, so it cannot submit, open windows or navigate the dashboard. `allow-downloads` lets the page save a `blob:` file with no host-enforced user gesture; only the browser's own download protections apply. A mandatory gesture would need a host-enforced export, not this token.
+- The frame is `sandbox="allow-scripts allow-downloads"`, with `browser_open` also the popup tokens below, and nothing else: no `allow-same-origin`, so the document has an opaque origin with no access to the dashboard's storage, cookies or token; no `allow-forms` or `allow-top-navigation`, so it cannot submit or navigate the dashboard. `allow-downloads` lets the page save a `blob:` file with no host-enforced user gesture; only the browser's own download protections apply. A mandatory gesture would need a host-enforced export, not this token.
 - The bundle is not loaded through `srcdoc`: a `srcdoc` document inherits the dashboard policy, whose `script-src 'self'` would refuse the bundle's inline script, and a policy inside the frame cannot lift an inherited one. Instead the Daemon serves the bundle at a dedicated authenticated route and the iframe's `src` points there, so the response carries its own policy. The frame request is initiated by the dashboard and is same-site, so cookie authentication applies; with device binding on, the dashboard first mints a short-lived ticket through a bound request, delivered as an `HttpOnly` cookie scoped to the page URL and accepted in place of the binding only on that page's GET for the still-live session that minted it (#4460). With token sign-in and no passphrase the cookie is the frame's only credential and a browser can drop it, so that ticket goes in the frame's address instead: it works once, for 60 seconds, for that page's GET, and gives no API access. Whoever reads the address before the frame loads can fetch the bundle's HTML once, which holds no user data. A page frame's 401 is itself framable, so the dashboard can say that the page could not sign in.
 - That route's policy is `sandbox allow-scripts allow-downloads; default-src 'none'; script-src 'unsafe-inline'; style-src 'unsafe-inline'; img-src data: blob:; media-src data: blob:; connect-src 'none'; form-action 'none'; base-uri 'none'; frame-ancestors 'self'`, with the frame-denying headers relaxed to same-origin on this route only. The `sandbox` directive is the isolation that holds on a direct visit: an authenticated user opening the bundle URL in a tab gets an opaque-origin document, not a dashboard-origin one, since `frame-ancestors` and the iframe attribute say nothing about top-level loads. As a second layer the route refuses any query string but that ticket and any request whose `Sec-Fetch-Dest` is present and not `iframe`; the header is absent outside secure contexts (plain HTTP by LAN IP), where the `sandbox` alone holds. `'unsafe-inline'` is deliberate: the bundle is the only content of an opaque-origin document that can load nothing else, so a nonce or hash would add serve-time work without narrowing anything. The policy blocks every other subresource load, fetch and connection, including the GitHub image hosts and `ws:`/`wss:` the dashboard policy permits. The host replaces a script tag whose src is `/plugin-page-bridge.js` with the script body, so the opaque document does not fetch it. The policy stays the one above.
 - The bridge host accepts the page's handshake only from the iframe it created (`event.source`; the opaque origin serialises as `null`, so `event.origin` is useless) and only when it echoes that opening's nonce, which the host puts in the frame URL's fragment. It then talks to the page only over the `MessagePort` the handshake transfers, since a frame's window survives navigation and cannot identify a document. For each request it validates the envelope version and schema, resolves plugin identity from that frame, checks the declared capability, and only then acts. Messages from another window and malformed envelopes are dropped; a well-formed request that fails its params, capability or mode check gets a typed error.
 - Sandbox and policy cover subresources, fetches, connections, forms, popups and navigation of other contexts. They do not fully cover the frame navigating itself: `navigate-to` was withdrawn from CSP; the dashboard's `frame-src 'self'` blocks cross-origin navigations the frame initiates in current Chromium and Firefox, but this ADR does not verify every engine or version, so a page leaving with bridge data in a URL stays a residual channel. It is accepted and bounded by the trust model: pages exist only for installed 
```

**File**: `docs/guides/web-dashboard.md` (modified, +1/-1)
```diff
@@ -275,7 +275,7 @@ The server also sets `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`,
 
 A page that declares `split_view` starts at full size, and a session it opens shows in a pane below it. Close the pane to give the page its full size back. From 1024px wide, a button in the pane's header moves the session beside the page and back, and the browser remembers the choice for each page; from 768px to 1023px the session is always below. In a narrower window the page opens the session itself instead. Drag the divider, or focus it and use the arrow keys, to resize the panes.
 
-A plugin page is framed with `sandbox="allow-scripts allow-downloads"` and served under its own policy (see [Pages](../plugin-api.md#pages)), so its script runs in an opaque origin: it cannot read the dashboard's token, binding secret, storage or cookies, call the API, or navigate the dashboard; it can save files to the downloads folder, subject to the browser's download protections. The host inlines `/plugin-page-bridge.js` for a page that names it, and the page loads no other subresource. Because a frame load cannot send the device-binding header or the token, the dashboard first mints a page ticket. It lasts 60 seconds and authenticates only that page. With a passphrase, the ticket rides an `HttpOnly` cookie scoped to that page's URL, works only for the still-signed-in session that minted it, and never appears in the frame URL or document. With the token alone, where the browser may have dropped the cookie, the ticket is in the frame URL and works once; the page can read it, but only after it is used. That route is the only one framable, and only by the dashboard.
+A plugin page is framed with `sandbox="allow-scripts allow-downloads"`, plus the tokens for [web links](../plugin-api.md#web-links) when its plugin declares `browser_open`, and served under its own policy (see [Pages](../plugin-api.md#pages)), so its script runs in an opaque origin: it cannot read the dashboard's token, binding secret, storage or cookies, call the API, or navigate the dashboard; it can save files to the downloads folder, subject to the browser's download protections. The host inlines `/plugin-page-bridge.js` for a page that names it, and the page loads no other subresource. Because a frame load cannot send the device-binding header or the token, the dashboard first mints a page ticket. It lasts 60 seconds and authenticates only that page. With a passphrase, the ticket rides an `HttpOnly` cookie scoped to that page's URL, works only for the still-signed-in session that minted it, and never appears in the frame URL or document. With the token alone, where the browser may have dropped the cookie, the ticket is in the frame URL and works once; the page can read it, but only after it is used. That route is the only one framable, and only by the dashboard.
 
 ### DNS rebinding
 
```

**File**: `docs/plugin-api.md` (modified, +16/-6)
```diff
@@ -409,7 +409,7 @@ Capabilities gate plugin resource access and host interactions. They are prompte
 | `clipboard.read` | Reading the clipboard. |
 | `clipboard.write` | Writing the clipboard. |
 | `notifications` | Showing messages in the dashboard and the TUI with `ui.notify`, and sending them to the user's devices as [push notifications](#phone-notifications). |
-| `browser_open` | Opening a URL in the user's browser from a command `action`, the worker method [`ui.open_url`](#opening-a-url), a page's [`openUrl`](#page-bridge) (on a host with schema 45 or newer), or a row status link from the TUI session menu or command palette. |
+| `browser_open` | Opening a URL in the user's browser from a command `action`, the worker method [`ui.open_url`](#opening-a-url), a page's [web links](#web-links) and [`openUrl`](#page-bridge) (on a host with schema 45 or newer), or a row status link from the TUI session menu or command palette. |
 | `composer.read` | Reading a click-scoped snapshot of the active ACP composer draft from a `composer-action`. |
 | `composer.write` | Publishing a host-validated draft edit from a `composer-action` UI-state payload. |
 | `acp.capabilities.read` | Discovering available agents and their advertised models/modes via `acp.capabilities.get` (`api_version >= 9`). |
@@ -1142,9 +1142,9 @@ entry = "dist/board.html"
 
 A page `id` uses only letters, digits, `-` and `_`, and is unique among the plugin's pages. `entry` follows the [screenshot path rules](#screenshots) with an `.html` extension and must resolve inside the plugin directory. A plugin may declare several pages.
 
-The entry must be one self-contained file: inline every script and style, and embed images, video and audio as `data:` or `blob:` URLs. The host serves only that file, at `GET /api/plugins/{id}/pages/{page_id}` for an active plugin, uncached. Its policy sandboxes the document (`sandbox allow-scripts allow-downloads`), so it gets an opaque origin even when the URL is opened directly, runs the inline script and style and `data:`/`blob:` images, video and audio, and blocks every other resource load, connection and form submission. On a click, the page may show a video or any other element full screen; older hosts refuse it, so check `document.fullscreenEnabled`. A script tag whose src is `/plugin-page-bridge.js`, quoted or not, is replaced with the script when the page is served, so the opaque document does not fetch the host. Load it to forward touches, host shortcuts, and focus. Schema 44 adds those hints. Do not raise `api_version` only to load the script. Set it to 44 when the plugin requires a host that accepts them. As a second layer, the URL refuses any query string but the host's own one-time `ticket` and any request whose `Sec-Fetch-Dest` is present and not `iframe`, and only the dashboard may frame it. Browsers send `Sec-Fetch-Dest` only over HTTPS or to localhost, so a dashboard reached over plain HTTP by LAN IP relies on the sandbox alone.
+The entry must be one self-contained file: inline every script and style, and embed images, video and audio as `data:` or `blob:` URLs. The host serves only that file, at `GET /api/plugins/{id}/pages/{page_id}` for an active plugin, uncached. Its policy sandboxes the document (`sandbox allow-scripts allow-downloads`, plus the [link tokens](#web-links) with `browser_open`), so it gets an opaque origin even when the URL is opened directly, runs the inline script and style and `data:`/`blob:` images, video and audio, and blocks every other resource load, connection and form submission. On a click, the page may show a video or any other element full screen; older hosts refuse it, so check `document.fullscreenEnabled`. A script tag whose src is `/plugin-page-bridge.js`, quoted or not, is replaced with the script when the page is served, so the opaque document does not fetch the host. Load it to forward touches, host shortcuts, and focus. Schema 44 adds those hints. Do not raise `api_version` only to load the script. Set it to 44 when the plugin requires a host that accepts them. As a second layer, the URL refuses any query string but the host's own one-time `ticket` and any request whose `Sec-Fetch-Dest` is present and not `iframe`, and only the dashboard may frame it. Browsers send `Sec-Fetch-Dest` only over HTTPS or to localhost, so a dashboard reached over plain HTTP by LAN IP relies on the sandbox alone.
 
-The dashboard opens a page at `/plugins/{id}/{page_id}`, from its TopBar button (with the `status-bar` badges, collapsed into a "+N" popover when the header is too narrow), its row under Search in the sidebar when `placement = "sidebar"` (in the TopBar instead while the sidebar is hidden), its row in the session drawer on a phone, or the command palette, in an iframe with `sandbox="allow-scripts allow-downloads"` and nothing else. A sidebar page opens inside the session layout with the sidebar and no Back button, and a header page takes the full width with Back. While an on
```

**File**: `src/server/api/plugins.rs` (modified, +37/-9)
```diff
@@ -5,6 +5,7 @@
 //! requires read-write mode AND an elevated session when login is enabled,
 //! mirroring the requires-elevation settings fields.
 
+use std::borrow::Cow;
 use std::collections::HashMap;
 use std::path::PathBuf;
 use std::sync::Mutex;
@@ -201,6 +202,23 @@ const PLUGIN_PAGE_CSP: &str = "sandbox allow-scripts allow-downloads; default-sr
     media-src data: blob:; connect-src 'none'; form-action 'none'; base-uri 'none'; \
     frame-ancestors 'self'";
 
+/// Lets a link the user clicks open a normal tab. The dashboard gives its iframe the same tokens.
+const PLUGIN_PAGE_LINK_TOKENS: &str = "allow-popups allow-popups-to-escape-sandbox";
+
+fn plugin_page_csp(opens_links: bool) -> Cow<'static, str> {
+    if !opens_links {
+        return Cow::Borrowed(PLUGIN_PAGE_CSP);
+    }
+    Cow::Owned(PLUGIN_PAGE_CSP.replacen(';', &format!(" {PLUGIN_PAGE_LINK_TOKENS};"), 1))
+}
+
+fn declares_browser_open(manifest: &aoe_plugin_api::PluginManifest) -> bool {
+    manifest
+        .capabilities
+        .iter()
+        .any(|capability| capability.as_str() == "browser_open")
+}
+
 const BRIDGE_SCRIPT_PATH: &str = "/plugin-page-bridge.js";
 
 /// Chrome blocks an opaque frame from fetching the dashboard host, so a page that
@@ -438,6 +456,7 @@ pub async fn serve_plugin_page(
     ) else {
         return StatusCode::NOT_FOUND.into_response();
     };
+    let csp = plugin_page_csp(declares_browser_open(&plugin.manifest));
     let resolved = tokio::task::spawn_blocking(move || {
         resolve_plugin_file(&dir, &rel, aoe_plugin_api::page_entry_path_ok)
     })
@@ -448,7 +467,7 @@ pub async fn serve_plugin_page(
     match tokio::fs::read(&path).await {
         Ok(mut bytes) => {
             inline_page_bridge(&mut bytes);
-            plugin_page_response_with(bytes, PLUGIN_PAGE_CSP)
+            plugin_page_response_with(bytes, &csp)
         }
         Err(_) => StatusCode::NOT_FOUND.into_response(),
     }
@@ -685,13 +704,8 @@ fn annotate_entry_plugin_names(body: &mut serde_json::Value) {
             .map(|p| p.manifest.name.as_str())
             .filter(|name| !name.is_empty())
             .unwrap_or(id);
-        let links_openable = plugin.is_some_and(|p| {
-            p.active()
-                && p.manifest
-                    .capabilities
-                    .iter()
-                    .any(|capability| capability.as_str() == "browser_open")
-        });
+        let links_openable =
+            plugin.is_some_and(|p| p.active() && declares_browser_open(&p.manifest));
         entry["plugin_name"] = json!(name);
         entry["links_openable"] = json!(links_openable);
     }
@@ -2616,7 +2630,13 @@ mod tests {
             .route(
                 "/page",
                 axum::routing::get(|| async {
-                    plugin_page_response_with(b"<p>hi</p>".to_vec(), PLUGIN_PAGE_CSP)
+                    plugin_page_response_with(b"<p>hi</p>".to_vec(), &plugin_page_csp(false))
+                }),
+            )
+            .route(
+                "/page-with-links",
+                axum::routing::get(|| async {
+                    plugin_page_response_with(b"<p>hi</p>".to_vec(), &plugin_page_csp(true))
                 }),
             )
             .route("/other", axum::routing::get(|| async { "ok" }))
@@ -2631,6 +2651,14 @@ mod tests {
                  connect-src 'none'; form-action 'none'; base-uri 'none'; frame-ancestors 'self'",
                 "SAMEORIGIN",
             ),
+            (
+                "/page-with-links",
+                "sandbox allow-scripts allow-downloads allow-popups allow-popups-to-escape-sandbox; \
+                 default-src 'none'; script-src 'unsafe-inline'; style-src 'unsafe-inline'; \
+                 img-src data: blob:; media-src data: blob:; connect-src 'none'; form-action 'none'; \
+                 base-uri 'none'; frame-ancestors 'self'",
+                "SAMEORIGIN",
+            ),
             ("/other", crate::server::access::CSP, "DENY"),
         ];
         for (path, csp, frame_options) in cases {
```

**File**: `web/playwright.config.ts` (modified, +8/-0)
```diff
@@ -30,5 +30,13 @@ export default defineConfig({
       name: "chromium",
       use: { browserName: "chromium" },
     },
+    // Opening a tab from a sandboxed frame is up to the engine. Elsewhere, set PLAYWRIGHT_ALL_ENGINES=1.
+    ...(process.env.CI || process.env.PLAYWRIGHT_ALL_ENGINES
+      ? (["firefox", "webkit"] as const).map((browserName) => ({
+          name: browserName,
+          use: { browserName },
+          testMatch: "**/plugin-page-links.spec.ts",
+        }))
+      : []),
   ],
 });
```

**File**: `web/src/components/plugin/PluginPageView.tsx` (modified, +29/-13)
```diff
@@ -98,13 +98,20 @@ function navigateToSession(id: string) {
   requestOpenSession(id, `/session/${encodeURIComponent(id)}`);
 }
 
+const SANDBOX = "allow-scripts allow-downloads";
+
+/** Lets a link the user clicks open a normal tab; the Daemon's page policy repeats both lists. `openUrl` cannot do
+ *  that in WebKit, which does not carry a click over a MessagePort. */
+const LINK_TOKENS = "allow-popups allow-popups-to-escape-sandbox";
+
 interface PageContext {
   readOnly: boolean;
   cityhall: boolean;
   pageUpdated: boolean;
   pluginId: string;
   pageId: string;
   link: string | null;
+  webLinks: boolean;
 }
 
 /** The `context` push: sent after `ready`, and again when `readOnly`, `cityhall` or `pageUpdated` changes. */
@@ -207,6 +214,7 @@ export function PluginPageView({
 }: Props) {
   const pages = usePluginPages();
   const page = pages?.find((p) => p.plugin_id === pluginId && p.id === pageId);
+  const opensLinks = page?.capabilities.includes("browser_open") ?? false;
   const link = page?.deep_link && isDeepLinkValue(rawLink) ? rawLink : null;
   const linkRef = useRef(link);
   const [attempt, setAttempt] = useState(0);
@@ -219,6 +227,8 @@ export function PluginPageView({
     nonce: string;
     /** The page's revision when the ticket was asked for; its frame shows this one or a newer one. */
     revision?: string | null;
+    /** Whether its links open by themselves: a sandbox applies only to the next document. */
+    webLinks: boolean;
     refused?: boolean;
   } | null>(null);
   const [lost, setLost] = useState(false);
@@ -241,10 +251,14 @@ export function PluginPageView({
   const [besidePref, toggleBeside] = usePersistedFlag(`aoe-plugin-page-split-beside:${pluginId}/${pageId}`, false);
   const side: SplitSide = roomForBeside && besidePref ? "beside" : "below";
   const ticket = page && minted?.url === page.url && minted.attempt === attempt ? minted : null;
+  const webLinks = ticket?.webLinks ?? false;
+  // A withdrawn permission ends with its document; a new one waits for the page's own reload.
+  if (webLinks && !opensLinks) setAttempt(attempt + 1);
   const loaded = !!ticket && loadedNonce === ticket.nonce;
   const revision = page?.revision;
   // Without a revision the file could not be read, or the Daemon is an older one.
-  const pageUpdated = !!ticket?.revision && !!revision && ticket.revision !== revision;
+  const newFile = !!ticket?.revision && !!revision && ticket.revision !== revision;
+  const pageUpdated = newFile || (!!ticket && opensLinks && !webLinks);
   // The split lives inside the framed page; an error in its place takes the session pane with it.
   const framed = !lost && !stalled && !(pages !== null && !page) && ticket?.src !== null && !ticket?.refused;
   const framing = framed && !!ticket?.src;
@@ -299,8 +313,9 @@ export function PluginPageView({
         pluginId,
         pageId,
         link: linkRef.current,
+        webLinks,
       }),
-    [readOnly, cityhall, pageUpdated, pluginId, pageId],
+    [readOnly, cityhall, pageUpdated, pluginId, pageId, webLinks],
   );
   // A second link while the page is open arrives here instead of remounting it.
   useEffect(() => {
@@ -355,33 +370,33 @@ export function PluginPageView({
     loads.current = 0;
     closePort(port);
     setTabs(null);
+    menuResolve.current?.(null);
+    setMenuRequest(null);
   }, []);
 
-  const revisionRef = useRef(revision);
+  const installed = useRef({ revision, webLinks: opensLinks });
   useEffect(() => {
-    revisionRef.current = revision;
-  }, [revision]);
+    installed.current = { revision, webLinks: opensLinks };
+  }, [revision, opensLinks]);
   const reloadRef = useRef<(channel: MessagePort) => Promise<void>>(() => Promise.resolve());
   useEffect(() => {
     reloadRef.current = async (channel) => {
       const src = pageUrl && (await mintPluginPageTicket(pageUrl));
       if (!src) throw new BridgeRefusal("failed", "The page could not be opened again.");
       if (port.current !== channel) return;
-      menuResolve.current?.(null);
-      setMenuRequest(null);
       nonce.current = newNonce();
-      setMinted({ url: pageUrl, attempt, src, nonce: nonce.current, revision });
+      setMinted({ url: pageUrl, attempt, src, nonce: nonce.current, revision, webLinks: opensLinks });
     };
-  }, [pageUrl, attempt, revision]);
+  }, [pageUrl, attempt, revision, opensLinks]);
   // The frame load authenticates with this ticket, so mint before rendering it.
   useEffect(() => {
     if (!pageUrl) return;
     let cancelled = false;
-    const revision = revisionRef.current;
+    const asked = installed.current;
     void mintPluginPageTicket(pageUrl).then((src) => {
       if (cancelled) return;
       nonce.current = newNonce();
-      setMinted({ url: pageUrl, attempt, src, nonce: nonce.current, revision });
+      setMinted({ url: pageUrl, attempt, src, nonce: nonce.current, ...asked });
     });
     return () => {
       cancelled = true;
@@ -474,13 +489,14 @
```

**File**: `web/src/components/plugin/__tests__/PluginPageView.test.tsx` (modified, +37/-0)
```diff
@@ -388,6 +388,7 @@ describe("PluginPageView", () => {
         pageId: "board",
         bridgeVersion: 1,
         link: null,
+        webLinks: false,
         inputBridge: true,
         headerTabs: true,
         inlineMedia: true,
@@ -541,6 +542,42 @@ describe("PluginPageView", () => {
     expect(pushes(channel.port, "context").map((c) => c.pageUpdated)).toEqual([false]);
   });
 
+  it("opens the page anew when an update drops its link permission, and offers a new one for its next reload", async () => {
+    const granted = { ...board, capabilities: [...board.capabilities, "browser_open"] };
+    const frameNow = async () => (await screen.findByTestId("plugin-page-frame")) as HTMLIFrameElement;
+    const popups = (f: HTMLIFrameElement) => f.getAttribute("sandbox")!.includes("allow-popups");
+    h.sessions.mockResolvedValue({ sessions: [{ id: "s" }] });
+    h.renderSessionMenu.mockReturnValue(<div data-testid="host-menu" />);
+    h.pages = [board];
+    const { frame, port, request, rerender, unmount } = await readyFrame();
+    h.pages = [granted];
+    rerender(<Host />);
+    expect(await frameNow()).toBe(frame);
+    expect(popups(frame)).toBe(false);
+    expect(pushes(port, "context").map((c) => [c.pageUpdated, c.webLinks])).toEqual([
+      [false, false],
+      [true, false],
+    ]);
+    await request({ aoeBridge: 1, id: "n", method: "reload" });
+    expect(await frameNow()).not.toBe(frame);
+    expect(popups(await frameNow())).toBe(true);
+    unmount();
+
+    h.mint.mockClear();
+    const open = await readyFrame();
+    await open.request({ aoeBridge: 1, id: "m", method: "session.contextMenu", params: { id: "s", x: 0, y: 0 } });
+    await screen.findByTestId("host-menu");
+    h.pages = [board];
+    open.rerender(<Host />);
+    const next = await frameNow();
+    expect(next).not.toBe(open.frame);
+    expect(next.src).not.toBe(open.frame.src);
+    expect(popups(next)).toBe(false);
+    expect(h.mint).toHaveBeenCalledTimes(2);
+    expect(open.port.close).toHaveBeenCalled();
+    expect(screen.queryByTestId("host-menu")).toBeNull();
+  });
+
   it("archives and trashes the target session, replying null or failed", async () => {
     h.pages = [{ ...board, capabilities: ["session.read", "session.write"] }];
     h.sessions.mockResolvedValue({ sessions: [{ id: "s" }] });
```

---

### Incident Patch 3: `30bb94a5` (2026-12-20)
**Commit Message**: fix(worktree): keep checkouts with uncommitted changes in worktree cleanup (#7556)

* fix(worktree): keep checkouts with uncommitted changes in worktree cleanup

`aoe worktree cleanup --force` deleted orphaned checkouts with uncommitted
changes, and the list did not say so. The list now marks them, and after the
prompt each checkout is read again and kept if it has changes or cannot be
read.
Cleanup prints the git command that removes it.

Interrupted purges are still removed: a half-deleted checkout always looks
changed.

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

* fix(worktree): never treat a session with an unfinished attach as orphaned

Its row names the old path, where no checkout is left. The Attach
reservation already protects it, so this only guards against a later
change that loses the reservation.

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

* fix(worktree): keep a checkout that cleanup listed as kept

If its changes were committed while the prompt waited, the second check found
it clean and cleanup deleted it, though the confirmed count left it out.

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

---------

Co-authored-by: Claude Opus 5.5 <[REDACTE

**File**: `docs/cli/reference.md` (modified, +1/-1)
```diff
@@ -1454,7 +1454,7 @@ Cleanup orphaned worktrees
 
 ###### **Options:**
 
-* `-f`, `--force` — Actually remove worktrees (default is dry-run)
+* `-f`, `--force` — Actually remove worktrees (default is dry-run), except those with uncommitted changes
 
 
 
```

**File**: `docs/guides/worktrees.md` (modified, +2/-0)
```diff
@@ -94,6 +94,8 @@ After `git worktree add`, a checkout with a `.gitmodules` file gets `git submodu
 Deleting a session prompts to remove an AoE-managed worktree, or pass
 `--delete-worktree`. Manual worktrees and non-worktree sessions are left alone.
 
+`aoe worktree cleanup --force` removes checkouts no session uses. It keeps one with uncommitted changes, or whose changes cannot be read, and prints the git command that removes it. Ignored files do not count as changes.
+
 ### Trashing relocates the worktree
 
 Trashing a managed worktree session moves its checkout into a sibling `.aoe-trash/<session-id>` holding directory via `git worktree move`. If relocation fails, the session remains in the trash and its recorded path is unchanged. The default branch checkout is protected as described below. A worktree that another session also uses stays where it is.
```

**File**: `src/cli/worktree.rs` (modified, +71/-17)
```diff
@@ -5,6 +5,7 @@ use clap::Subcommand;
 use std::collections::HashSet;
 use std::path::PathBuf;
 
+use crate::git::cleanup::may_have_uncommitted_changes;
 use crate::git::{GitWorktree, WorktreeEntry};
 use crate::session::deletion::{scan_paths_in_use, PathsInUse};
 use crate::session::orphans::{
@@ -26,7 +27,7 @@ pub enum WorktreeCommands {
 
     /// Cleanup orphaned worktrees
     Cleanup {
-        /// Actually remove worktrees (default is dry-run)
+        /// Actually remove worktrees (default is dry-run), except those with uncommitted changes
         #[arg(short = 'f', long = "force")]
         force: bool,
     },
@@ -186,11 +187,14 @@ pub(crate) fn purging_paths(orphans: &[WorktreeEntry]) -> HashSet<PathBuf> {
 
 /// Removes the listed orphaned worktrees and returns how many were removed. An abandoned purge is
 /// removed only while it is still marked and its claim held: recovery may since have kept it for
-/// a session to adopt.
+/// a session to adopt. Any other checkout with uncommitted changes, now or when listed (`changed`),
+/// is kept; an interrupted purge always looks changed, and its session was already deleted on
+/// request.
 pub(crate) fn remove_orphaned_worktrees(
     git_wt: &GitWorktree,
     orphans: &[WorktreeEntry],
     purging: &HashSet<PathBuf>,
+    changed: &HashSet<PathBuf>,
 ) -> usize {
     let mut removed = 0;
     for wt in orphans {
@@ -206,6 +210,15 @@ pub(crate) fn remove_orphaned_worktrees(
         } else if GitWorktree::is_purging(&wt.path) {
             eprintln!("✗ Skipped {}: its purge is in progress", wt.path.display());
             continue;
+        } else if changed.contains(&wt.path) || may_have_uncommitted_changes(&wt.path) {
+            // Git needs the second --force because AoE locks its worktrees.
+            eprintln!(
+                "✗ Kept {}: it had uncommitted changes, or could not be read. To remove it anyway:\n    git -C {} worktree remove --force --force {}",
+                wt.path.display(),
+                shell_words::quote(&git_wt.repo_path.to_string_lossy()),
+                shell_words::quote(&wt.path.to_string_lossy()),
+            );
+            continue;
         } else {
             None
         };
@@ -235,6 +248,7 @@ pub(crate) fn remove_confirmed_worktrees(
     git_wt: &GitWorktree,
     orphans: &[WorktreeEntry],
     purging: &HashSet<PathBuf>,
+    changed: &HashSet<PathBuf>,
 ) -> Result<usize> {
     let _transition = crate::session::StorageTransition::acquire()?;
     let storages = crate::session::list_profiles()?
@@ -257,7 +271,7 @@ pub(crate) fn remove_confirmed_worktrees(
         for wt in &kept {
             eprintln!("✗ Skipped {}: a session now uses it", wt.path.display());
         }
-        Ok(remove_orphaned_worktrees(git_wt, &free, purging))
+        Ok(remove_orphaned_worktrees(git_wt, &free, purging, changed))
     })?
 }
 
@@ -296,6 +310,12 @@ async fn cleanup_orphaned(profile: &str, force: bool) -> Result<()> {
         }
     }
     let purging = purging_paths(&orphaned_worktrees);
+    let changed: HashSet<PathBuf> = orphaned_worktrees
+        .iter()
+        .filter(|wt| !purging.contains(&wt.path) && may_have_uncommitted_changes(&wt.path))
+        .map(|wt| wt.path.clone())
+        .collect();
+    let removable = orphaned_worktrees.len() - changed.len();
 
     if !protected_worktrees.is_empty() {
         println!("Skipped (default-branch checkouts, never removed):\n");
@@ -330,6 +350,9 @@ async fn cleanup_orphaned(profile: &str, force: bool) -> Result<()> {
             let branch = wt.branch.as_ref().unwrap_or(&unknown);
             println!("  • {}", wt.path.display());
             println!("    Branch: {}", branch);
+            if changed.contains(&wt.path) {
+                println!("    Uncommitted changes: kept");
+            }
         }
         println!();
     }
@@ -339,18 +362,15 @@ async fn cleanup_orphaned(profile: &str, force: bool) -> Result<()> {
         println!();
         println!("What would be cleaned up:");
         println!("  - {} orphaned sessions", orphaned_sessions.len());
-        println!("  - {} orphaned worktrees", orphaned_worktrees.len());
+        println!("  - {removable} orphaned worktrees");
         return checked;
     }
 
     use std::io::{self, Write};
 
     print!("\nProceed with cleanup? This will:\n");
     println!("  - Remove {} sessions from aoe", orphaned_sessions.len());
-    println!(
-        "  - Delete {} worktree directories",
-        orphaned_worktrees.len()
-    );
+    println!("  - Delete {removable} worktree directories");
     print!("(y/N): ");
     io::stdout().flush()?;
 
@@ -376,7 +396,8 @@ async fn cleanup_orphaned(profile: &str, force: bool) -> Result<()> {
         let main_repo = GitWorktree::find_main_repo(&current_dir)?;
         let git_wt = GitWorktree::new(main_repo)?;
 
-        removed_count += remove_confirmed_worktrees(&git_wt, &orphaned_worktrees, &purging)?;
+        removed_count +=
+       
```

**File**: `src/git/cleanup.rs` (modified, +14/-8)
```diff
@@ -196,26 +196,32 @@ pub fn is_not_a_worktree_error(error: &str) -> bool {
 /// the caller treats this as "no list available" and falls back to the bare
 /// stderr.
 pub fn list_dirty_files(worktree_path: &Path) -> Vec<String> {
-    let Ok(repo) = open_repo_at(worktree_path) else {
-        return Vec::new();
-    };
+    dirty_files(worktree_path).unwrap_or_default()
+}
+
+/// Whether `worktree_path` has modified, staged or untracked files. A checkout that cannot be read
+/// counts as changed.
+pub fn may_have_uncommitted_changes(worktree_path: &Path) -> bool {
+    dirty_files(worktree_path).map_or(true, |files| !files.is_empty())
+}
+
+fn dirty_files(worktree_path: &Path) -> Result<Vec<String>, git2::Error> {
+    let repo = open_repo_at(worktree_path)?;
 
     let mut opts = git2::StatusOptions::new();
     opts.include_untracked(true)
         .recurse_untracked_dirs(true)
         .include_ignored(false);
 
-    let Ok(statuses) = repo.statuses(Some(&mut opts)) else {
-        return Vec::new();
-    };
+    let statuses = repo.statuses(Some(&mut opts))?;
 
     let mut out = Vec::new();
     for entry in statuses.iter() {
         let path = entry.path().unwrap_or("<unreadable path>").to_string();
         let label = describe_status(entry.status());
         out.push(format!("{} {}", label, path));
     }
-    out
+    Ok(out)
 }
 
 fn describe_status(status: git2::Status) -> &'static str {
@@ -334,7 +340,7 @@ pub fn is_submodule_blocker(error: &str) -> bool {
 /// The target is resolved against the worktree, since aoe rewrites every
 /// managed worktree's pointer to a relative path in `create_worktree` and git
 /// itself writes one under `worktree.useRelativePaths`.
-pub(crate) fn read_linked_worktree_gitdir(worktree_path: &Path) -> Option<PathBuf> {
+pub fn read_linked_worktree_gitdir(worktree_path: &Path) -> Option<PathBuf> {
     let contents = std::fs::read_to_string(worktree_path.join(".git")).ok()?;
     let raw = contents
         .lines()
```

**File**: `src/session/orphans.rs` (modified, +4/-1)
```diff
@@ -35,7 +35,10 @@ pub(super) fn purge_aside_path(inst: &Instance) -> Option<PathBuf> {
 /// A row is orphaned once its checkout is gone and no lifecycle operation, such as a purge that
 /// may restore it, has it reserved.
 pub fn is_orphaned_session(inst: &Instance, now: crate::time::Timestamp) -> bool {
-    if inst.has_fresh_lifecycle_reservation(now) || inst.has_pending_trash() {
+    if inst.has_fresh_lifecycle_reservation(now)
+        || inst.has_pending_trash()
+        || inst.pending_attach_move.is_some()
+    {
         return false;
     }
     if inst.worktree_info.is_some() {
```

#### Recent Merged Pull Requests:
- **PR #7601** (2026-12-20): feat(plugins): let a plugin page write to the clipboard in Chrome (@njbrake)
- **PR #7600** (2026-12-20): perf(plugins): let the browser keep a plugin page and ask before each use (@njbrake)
- **PR #7578** (2026-12-20): fix(web): say connector instead of ACP adapter on the page (@njbrake)
- **PR #7577** (2026-12-20): feat(serve): transcribe speech with ElevenLabs and xAI (@njbrake)
- **PR #7576** (2026-12-20): docs(plugin-api): say when the host mints a preassigned session id (@klubrake)
- **PR #7574** (2026-12-20): refactor(server): decouple cli session selection (@jerome-benoit)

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

## X. session): recover restored tmux name collisions

**RULE**:
When implementing operations in `aoe-daemon-client/src/error.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in agent-of-empires/agent-of-empires. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `f682c35c`: session): recover restored tmux name collisions. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `aoe-daemon-client/src/error.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
    RestoredShellCollision,
            Self::RestoredShellCollision => "restored_shell_collision",
            | Self::RestoredShellCollision
            b"restored_shell_collision" => Self::RestoredShellCollision,
            RestoredShellCollision,
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `f682c35c` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

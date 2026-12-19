# Domain G — Architecture Intelligence: Architecture Intelligence: agent-of-empires-agent-of-empires-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "agent-of-empires-agent-of-empires-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-19T04:02:42.322Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-agent-of-empires-agent-of-empires-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [agent-of-empires-agent-of-empires-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-19T04:02:42.322Z`  
> **Learning ID**: `LEARN-EVO-agent-of-empires-agent-of-empires-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), I (Content & Information Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), B (Product Intelligence), L (Deployment & Operations Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 54%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from agent-of-empires-agent-of-empires-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/agent-of-empires-agent-of-empires-learnings.md`  
> **Source**: github ([https://github.com/agent-of-empires/agent-of-empires](https://github.com/agent-of-empires/agent-of-empires))  
> **Source Version**: `c53df8e8`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-19T04:02:23.550Z  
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
> **Harvest Timestamp**: 2026-12-19T04:02:23.544Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `agent-of-empires/agent-of-empires`
- **Description**: Manage multiple Claude Code, OpenCode agents from either TUI or Web for easy access on mobile. Also supports Mistral Vibe, Codex CLI, Gemini CLI, Pi.dev, Copilot CLI, Factory Droid Coding.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 5510 stars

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
- **Issue #7405** (2026-12-18): **Daemon child still inherits AOE_DAEMON_TOKEN, AOE_DAEMON_PASSPHRASE and AOE_CITYHALL_BUNDLE_TOKEN into spawned agents**
  *Symptoms*: Raised in review of #7343: these secrets are inherited by spawned agents the same way `AOE_SERVE_PASSPHRASE` was. Decide per variable whether to strip it before the runtime starts.  Follow-up to #6463 / PR #7343.
  **Post-Mortem & Fix Analysis**:
  > <!-- coderabbit-ai-generated:v1 -->  <!-- This is an auto-generated issue plan by CodeRabbit --> <details> <summary>🔗 Related PRs</summary> <dl> <dd> <br>  agent-of-empires/agent-of-empires#7343 - fix(serve): strip AOE_SERVE_PASSPHRASE from the daemon child environment (`#6463`) [open] </dd> </dl> </details>  --- <details> <summary>📝 Issue Planner</summary> <dl> <dd> <br>  <sub>Check the box below or use the `@coderabbitai plan` command to generate an implementation plan and prompts that you can use with your favorite coding assistant.</sub>  - [ ] <!-- {"checkboxId":"8d4f2b9c-3e1a-4f7c-a9b2-d5e8f1c4a7b9"} --> Create Plan </dd> </dl> </details>   --- <details> <summary> 🧪 Issue enrichment is currently in open beta.</summary> <dl> <dd> <br>   You can configure auto-planning by selecting labels in the issue_enrichment configuration.  To disable automatic issue enrichment, add the following to your `.coderabbit.yaml`: ```yaml issue_enrichment:   auto_enrich:     enabled: false ``` </dd
  > Folded into #7403. All three variables get stripped: the Daemon needs `AOE_CITYHALL_BUNDLE_TOKEN` once at startup and never needs the other two.  _Note: this comment was drafted by Claude Opus 5.5 via back-and-forth with @njbrake. The reasoning and decisions are his; the prose is Claude's._

- **Issue #7404** (2026-12-18): **Old tmux server keeps AOE_SERVE_PASSPHRASE until it restarts**
  *Symptoms*: A tmux server started by a daemon from before #7343 holds `AOE_SERVE_PASSPHRASE` in its global environment, and new panes inherit it until the server restarts. Consider unsetting it in the tmux global environment on daemon start.  Follow-up to #6463 / PR #7343.
  **Post-Mortem & Fix Analysis**:
  > Folded into #7403: one fix clears the Daemon's own environment and the tmux server's global environment for all four secrets.  _Note: this comment was drafted by Claude Opus 5.5 via back-and-forth with @njbrake. The reasoning and decisions are his; the prose is Claude's._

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

### Incident Patch 1: `a65a96bb` (2026-12-18)
**Commit Message**: fix(session): preserve terminal input ownership (#5083)

* fix(acp): reconcile operation failures with retained control

- Preserve ordered completion publication and supervisor-owned live recovery.
- Block queued prompts until retained callbacks resolve.
- Retain verified launch ownership and current main diagnostics.

* fix(session): reconcile evidence-bound native recovery

- Preserve physical input targeting and current-main lifecycle gates.
- Keep same-server absence proofs and declared-agent permission responses fenced.
- Migrate existing takeover, WebSocket and OMP fixtures to current contracts.

* fix(session): preserve revival across admission

- Keep canonical executable tracking and upstream sandbox admission.
- Resolve implicit revival hooks without replacing captured ownership.
- Surface uncertain conversion restarts without discarding runtime state.

* fix(session): reconcile terminal handoff ownership

Preserve physical launch receipts while allowing a selector refusal
to finish without adopting a pane.

* fix(acp): preserve failure evidence across close

Preserve rejected prompt recovery and hand delivered runner outcomes
to the terminal publisher before allowing EO

**File**: `aoe-daemon-client/src/wire.rs` (modified, +3/-0)
```diff
@@ -1155,6 +1155,9 @@ pub struct TerminalTarget {
     /// Foreground identity captured for an already-running, process-confirmed agent.
     #[serde(default, skip_serializing_if = "Option::is_none")]
     pub agent_pane_identity: Option<AgentPaneIdentity>,
+    /// Physical pane confirmed by Ensure, independent of foreground recovery.
+    #[serde(default, skip_serializing_if = "Option::is_none")]
+    pub input_pane: Option<crate::LegacyToolObservation>,
 }
 
 #[derive(Serialize, Deserialize)]
```

**File**: `docs/guides/configuration.md` (modified, +1/-1)
```diff
@@ -496,7 +496,7 @@ vt_live = true
 
 Detection for the per-option modes (`mouse`, `clipboard`) reads `~/.tmux.conf`, `$XDG_CONFIG_HOME/tmux/tmux.conf`, and `~/.config/tmux/tmux.conf`, looking for a `set` / `setw` of the option. It is deliberately conservative: an option reached via `source-file`, wrapped in `if-shell`, guarded by a false `%if`, or set from inside a key binding (`bind m set -g mouse`) is not detected, and aoe applies its own value. Set the mode to `"disabled"` if you keep yours in one of those places. `/etc/tmux.conf` is not consulted; it is not your file.
 | `socket_name` | unset | Private tmux server name (`tmux -L <name>`), separating AoE from hand-managed sessions. Leave unset to share the default server. Bare names only; `/` or `\` is ignored. Applied at the next AoE start. Global/profile only. |
-| `vt_live` | `true` | Render agent previews and the web dashboard's agent terminal from a persistent VT channel: `tmux pipe-pane` streams the pane into an in-process terminal grid, and on tmux 3.8 or newer keystrokes go back over the same socket (older tmux keeps `send-keys`). The paired host and container shells and every fallback keep tmux's rendered `capture-pane` snapshots to avoid prompt-paint races; there a raw observer retains OSC 52 clipboard forwarding and wakes the capture loop on pane output, without affecting rendering. A split window is composited from `capture-pane` snapshots, with the TUI preview keeping pane 0 on its VT grid. Disabling this setting puts every surface on the slower `capture-pane` / `send-keys` path. Applies in place on the next TUI capture cycle. |
+| `vt_live` | `true` | Stream agent terminal output through a persistent [VT channel](live-mode.md#the-vt-live-transport). Disabling it switches rendering to `capture-pane` snapshots; it does not change managed input delivery. Applies on the next TUI capture cycle and when a web terminal reconnects. |
 
 ## systemd
 
```

**File**: `docs/guides/live-mode.md` (modified, +1/-1)
```diff
@@ -68,7 +68,7 @@ If the session's tmux window is split, by hand or by an agent that spawns a pane
 
 ## The VT live transport
 
-The TUI's agent preview and the dashboard's agent terminal render through a persistent VT channel by default: `tmux pipe-pane` streams the agent's raw output into an in-process terminal grid, and on tmux 3.8 or newer your keystrokes travel back over the same socket (on older tmux that socket can crash the server when the agent has just exited, so keystrokes stay on `send-keys`). Compared to the polling path (`capture-pane` scrapes plus a `send-keys` fork per keystroke), echo and streaming output land with near-attach latency, agent clipboard writes (OSC 52) reach your clipboard, and a full-screen agent that brackets its repaints in synchronized output is shown only between brackets, never mid-redraw.
+The TUI's agent preview and the dashboard's agent terminal render through a persistent VT channel by default. `tmux pipe-pane` streams the agent's raw output into an in-process terminal grid instead of polling `capture-pane`. Agent clipboard writes (OSC 52) reach your clipboard, and synchronized output keeps partial repaints off screen. Managed terminal input uses separate tmux commands that check the original pane identity before delivering keys or paste.
 
 The channel needs tmux 3.4 or newer. A pane that cannot arm one, a grid that could not be seeded or is catching up with a resize, an older tmux, or a non-Unix host falls back to polling automatically: everything still works, with more latency and no synchronized-output hold. A split window is composited from `capture-pane` snapshots, with the TUI preview keeping pane 0 on its VT grid. The paired host and container shells always render from `capture-pane` snapshots, which avoids prompt-paint races. On Unix they arm a raw `pipe-pane` observer that wakes the capture loop on pane output and forwards OSC 52, so an idle shell is not captured repeatedly. If the observer cannot arm, dies, or the pane already has a `pipe-pane` of your own, or the window is split into several panes, they poll on a timer instead.
 
```

**File**: `docs/guides/web/terminal.md` (modified, +3/-1)
```diff
@@ -8,7 +8,7 @@ For tmux-backed sessions the dashboard renders the agent's pane as a live termin
 
 The agent pane is streamed the same way on desktop and on a phone. The server renders the pane and pushes its rows over a WebSocket; the dashboard draws them as real text, so scrolling, selection and zoom are the browser's own. There is no xterm.js and no PTY attach.
 
-Where it can, the server renders from the [VT live transport](../live-mode.md#the-vt-live-transport): the pane's output streams through `tmux pipe-pane` into an in-process terminal grid, a frame is published the moment the grid changes, and on tmux 3.8 or newer keystrokes travel back over the same socket (older tmux keeps `send-keys`). Full-screen agents that bracket each repaint in synchronized output (Claude Code's fullscreen renderer, for example) are published only between brackets, so the page never paints a half-drawn screen. Only rows that changed are sent after the first frame. When the transport is unavailable (tmux older than 3.4, `[tmux] vt_live = false`, a split window, or a pane whose grid could not be seeded), the server falls back to `tmux capture-pane` snapshots on a 50 ms cadence (paired shells capture on pane output instead when their observer is armed) and delivers input with `tmux send-keys`. The fallback cannot withhold a half-drawn repaint. The terminal debug overlay shows which transport a session is using.
+The server uses the [VT live transport](../live-mode.md#the-vt-live-transport) for output where available. It sends changed rows and withholds partial repaints from agents that use synchronized output. Otherwise it sends `tmux capture-pane` snapshots, which cannot withhold a partial repaint. In either mode, managed keystrokes and paste use tmux commands that check the pane identity. The terminal debug overlay shows which output transport is in use.
 
 Scrolling up into history widens the window the server sends and surfaces a **Back to live** button; scrolling back to the bottom (or clicking it) returns to the live tail. The agent keeps running while you read.
 
@@ -51,6 +51,8 @@ For a sandboxed session, a **Host** / **Container** control on the dock's tab st
 
 If the WebSocket drops (network blip, tunnel re-auth, daemon restart), the terminal reconnects on a fast-start retry ladder (200ms, 400ms, 800ms, 1.5s, 3s, 6s, 10s) so transient warm-up failures recover in well under five seconds. A **Reconnecting…** banner shows only once a drop outlasts two seconds, so a phone resuming from the background redials quietly, and not while the dashboard's Daemon unreachable banner already says so. Once the ladder is spent, **Connection lost** offers **Retry**; an exited agent shows **Agent exited** with **Restart** instead of looping.
 
+Keystrokes typed during a redial are not queued for the new pane.
+
 ### Terminal WebSocket close codes
 
 When the browser fails to reach a working terminal, the disconnect banner shows the close code returned by the server:
```

**File**: `src/daemon/live.rs` (modified, +3/-0)
```diff
@@ -126,6 +126,9 @@ pub enum LiveServerMessage {
         #[cfg_attr(feature = "typescript", ts(optional))]
         owner: Option<LiveOwnerKind>,
     },
+    /// The Daemon could not confirm delivery of all bytes in an input frame.
+    #[serde(rename = "input_unconfirmed")]
+    InputUnconfirmed,
     /// An OSC 52 copy from the pane, for the viewer's own clipboard.
     #[serde(rename = "clipboard")]
     Clipboard { text: String },
```

**File**: `src/server/api/sessions/ensure.rs` (modified, +19/-6)
```diff
@@ -135,13 +135,14 @@ pub async fn ensure_tool(
                 &state,
                 instance,
                 crate::session::AuxiliaryTarget::Tool { tool_name },
+                tool.session_name().to_owned(),
             )
             .await
-            .map(|cursor| (tool, created, cursor, identity))
+            .map(|(cursor, receipt)| (tool, created, cursor, identity, receipt))
         }
         Err(error) => Err(error),
     };
-    let (tool, created, cursor, (lifecycle_generation, profile)) = match result {
+    let (tool, created, cursor, (lifecycle_generation, profile), receipt) = match result {
         Ok(tool) => tool,
         Err(error) => {
             if let Some(response) = lifecycle_rejection(&state, &error) {
@@ -185,6 +186,7 @@ pub async fn ensure_tool(
             agent_process_confirmed: false,
             agent_pane_id: None,
             agent_pane_identity: None,
+            input_pane: Some(receipt),
         }),
     )
 }
@@ -335,7 +337,7 @@ pub(super) async fn agent_target_response(
         );
         anyhow::ensure!(!instance.is_structured(), AgentTargetUnavailable);
         native.configuration(Some(&instance.source_profile))?;
-        let (name, agent_process_confirmed, agent_pane_id, agent_pane_identity) =
+        let (name, agent_process_confirmed, agent_pane_id, agent_pane_identity, input_pane) =
             agent_pane_in(&instance, true, |name, pane, confirmed| {
                 let eligible = already_running && confirmed;
                 let identity = if eligible && pane.pane_pid.is_some() {
@@ -354,11 +356,16 @@ pub(super) async fn agent_target_response(
                 } else {
                     None
                 };
+                let input_pane = crate::tmux::Session::from_name(name)
+                    .observe_input_pane(&pane.pane_id)
+                    .ok()
+                    .filter(|receipt| receipt.identity.pane_pid == pane.pane_pid);
                 (
                     name.to_owned(),
                     confirmed,
                     eligible.then(|| pane.pane_id.clone()),
                     identity,
+                    input_pane,
                 )
             })?
             .ok_or(AgentTargetUnavailable)?;
@@ -384,6 +391,7 @@ pub(super) async fn agent_target_response(
                 agent_process_confirmed,
                 agent_pane_id,
                 agent_pane_identity,
+                input_pane,
             },
             ownership,
         ))
@@ -526,6 +534,7 @@ pub async fn ensure_terminal(
             index,
             body.size.map(|size| (size.cols.get(), size.rows.get())),
             &native,
+            None,
         )?;
         Ok((terminal, created, instance))
     })
@@ -544,13 +553,14 @@ pub async fn ensure_terminal(
                 &state,
                 instance,
                 crate::session::AuxiliaryTarget::Host { index },
+                terminal.name().to_owned(),
             )
             .await
-            .map(|cursor| (terminal, created, cursor, identity))
+            .map(|(cursor, receipt)| (terminal, created, cursor, identity, receipt))
         }
         Err(error) => Err(error),
     };
-    let (terminal, created, cursor, (lifecycle_generation, profile)) = match result {
+    let (terminal, created, cursor, (lifecycle_generation, profile), receipt) = match result {
         Ok(result) => result,
         Err(error) => {
             if let Some(response) = lifecycle_rejection(&state, &error) {
@@ -583,6 +593,7 @@ pub async fn ensure_terminal(
                 agent_process_confirmed: false,
                 agent_pane_id: None,
                 agent_pane_identity: None,
+                input_pane: Some(receipt),
             }),
         ),
     )
@@ -626,7 +637,9 @@ pub async fn ensure_container_terminal(
     let size = body.size.map(|size| (size.cols.get(), size.rows.get()));
     drop(guard);
     drop(namespace);
-    match crate::server::pane::ensure_native_container_terminal(&state, &id, q.index, size).await {
+    match crate::server::pane::ensure_native_container_terminal(&state, &id, q.index, size, None)
+        .await
+    {
         Ok((target, cursor)) => {
             let status = if matches!(&target.status, crate::daemon::TerminalTargetStatus::Created) {
                 StatusCode::CREATED
```

**File**: `src/server/api/sessions/lifecycle.rs` (modified, +99/-5)
```diff
@@ -2489,6 +2489,7 @@ pub async fn start_session(
                     None,
                     RestartOrigin::Explicit,
                     None,
+                    None,
                 ))
                 .await;
             }
@@ -2575,6 +2576,7 @@ async fn explicit_restart(
         expected_generation,
         RestartOrigin::Explicit,
         swap.as_ref().map(|(_, claim)| claim.clone()),
+        None,
     ))
     .await;
     if response.status().is_success() {
@@ -3853,6 +3855,27 @@ pub(super) async fn prepare_agent_session(
         None,
         RestartOrigin::Explicit,
         None,
+        None,
+    ))
+    .await
+}
+
+pub(super) async fn prepare_agent_session_for_send(
+    state: Arc<AppState>,
+    id: String,
+    admission: Arc<super::send::SendAdmission>,
+) -> axum::response::Response {
+    Box::pin(prepare_agent_session_inner(
+        state,
+        id,
+        Ok(None),
+        None,
+        AgentPreparation::Ensure,
+        None,
+        None,
+        RestartOrigin::Explicit,
+        None,
+        Some(admission),
     ))
     .await
 }
@@ -3951,6 +3974,7 @@ pub(super) async fn failover_account_swap_with(
             generation,
         },
         Some(claim.clone()),
+        None,
     )
     .await;
     after_restart.await;
@@ -4091,6 +4115,7 @@ pub(crate) async fn recovery_restart(
         Some(expected_generation),
         RestartOrigin::StartupRecovery,
         None,
+        None,
     )
     .await
 }
@@ -4155,6 +4180,7 @@ async fn prepare_agent_session_inner(
     expected_generation: Option<u64>,
     restart_origin: RestartOrigin,
     failover_claim: Option<Arc<FailoverClaim>>,
+    send_admission: Option<Arc<super::send::SendAdmission>>,
 ) -> axum::response::Response {
     let report_start = guarded_start.is_some();
     let local_start_owner = guarded_start
@@ -4422,6 +4448,7 @@ async fn prepare_agent_session_inner(
     let explicit_restart = matches!(restart_origin, RestartOrigin::Explicit);
     let worker_state = state.clone();
     let worker_claim = failover_claim.clone();
+    let worker_send = send_admission.clone();
     let result = tokio::task::spawn_blocking(move || -> anyhow::Result<_> {
         use crate::session::SessionStore;
         let profile = instance.source_profile.clone();
@@ -4652,6 +4679,9 @@ async fn prepare_agent_session_inner(
                     .into_iter()
                     .find(|row| row.id == instance.id)
                     .ok_or(LifecycleTargetError::Missing)?;
+                if let Some(admission) = &worker_send {
+                    admission.check(&native, &snapshot)?;
+                }
                 if expected_terminal_profile.is_some() {
                     snapshot.ensure_startable()?;
                     check_terminal_start_target(
@@ -4694,6 +4724,13 @@ async fn prepare_agent_session_inner(
                         Some(outcome)
                     } else {
                         Some(snapshot.capture_revival_target().and_then(|target| {
+                            if let Some(admission) = &worker_send {
+                                anyhow::ensure!(
+                                    target.as_ref().map(|target| target.observation())
+                                        == admission.pane.as_ref(),
+                                    crate::session::LifecycleReservationError::Superseded
+                                );
+                            }
                             if target.as_ref().is_some_and(|target| {
                                 target.state != crate::tmux::utils::PaneProbe::Dead
                             }) {
@@ -4723,6 +4760,9 @@ async fn prepare_agent_session_inner(
                 if worker_state.cityhall_mode && !row.is_structured() {
                     return Err(LifecycleTargetError::CityHall.into());
                 }
+                if let Some(admission) = &worker_send {
+                    admission.check(&native, row)?;
+                }
                 if let Some(body) = &worker_restart {
                     restart_before = (!row.is_structured()).then(|| Box::new(row.clone()));
                     row.source_profile.clone_from(&profile);
@@ -4935,6 +4975,8 @@ async fn prepare_agent_session_inner(
         .await;
     let guard = lock.lock().await;
     let mut restart_identity = None;
+    let mut send_launch_pane = None;
+    let final_send_admission = send_admission.clone();
     let result = match hooked {
         Ok(Ok(Some((reservation, mut started, native, hooks, conversation_carry)))) => {
             tokio::task::spawn_blocking(move || -> anyhow::Result<_> {
@@ -4956,12 +4998,26 @@ async fn prepare_agent_session_inner(
                     conversation_carry: conversation_carry.1,
                 };
                 let mut prior_session_id = None;
-                let outcome = if report_start {
+                let finalized = if let Some(admission) = &final_send_admission {
+                   
```

**File**: `src/server/api/sessions/send.rs` (modified, +315/-47)
```diff
@@ -48,11 +48,73 @@ pub(crate) struct TerminalSendError {
 
 /// Which pane a terminal send types into, and how long it waits there for a draft to clear.
 pub(crate) struct SendPane {
-    /// A pane the caller already checked (MCP's dialog check), addressed instead of the live one.
-    pub checked: Option<String>,
+    pub checked: Option<CheckedSendPane>,
     pub draft_wait: std::time::Duration,
 }
 
+#[derive(Debug)]
+pub(crate) struct CheckedSendPane {
+    id: String,
+    created: crate::time::Timestamp,
+    generation: u64,
+    profile: String,
+    profile_identity: Option<(u64, u64)>,
+    physical: crate::session::LegacyToolObservation,
+}
+
+impl CheckedSendPane {
+    pub(crate) fn capture(
+        instance: &Instance,
+        session: &crate::tmux::Session,
+        pane: &str,
+    ) -> anyhow::Result<Self> {
+        let profile_identity = crate::session::Storage::open_reference(&instance.source_profile)
+            .and_then(|storage| storage.bound_profile_identity())
+            .ok();
+        Ok(Self {
+            id: instance.id.clone(),
+            created: instance.created_at,
+            generation: instance.lifecycle_generation,
+            profile: instance.source_profile.clone(),
+            profile_identity,
+            physical: session.observe_input_pane(pane)?,
+        })
+    }
+
+    #[cfg(test)]
+    pub(crate) fn pane_id(&self) -> &str {
+        &self.physical.identity.pane_id
+    }
+
+    fn check(
+        &self,
+        native: &crate::server::session_store::NativeSessionStore,
+        row: &Instance,
+    ) -> anyhow::Result<()> {
+        anyhow::ensure!(
+            self.generation == row.lifecycle_generation,
+            crate::session::LifecycleReservationError::Superseded
+        );
+        self.check_scope(native, row)
+    }
+
+    fn check_scope(
+        &self,
+        native: &crate::server::session_store::NativeSessionStore,
+        row: &Instance,
+    ) -> anyhow::Result<()> {
+        use crate::session::SessionStore;
+        anyhow::ensure!(
+            self.id == row.id
+                && self.created == row.created_at
+                && self.profile == row.source_profile
+                && self.profile_identity == Some(native.storage().bound_profile_identity()?),
+            crate::session::LifecycleReservationError::Superseded
+        );
+        Ok(())
+    }
+}
+
 impl SendPane {
     /// The session's live pane, with [`INPUT_LINE_WAIT`] for a draft.
     pub(crate) const LIVE: SendPane = SendPane {
@@ -88,6 +150,103 @@ pub(crate) async fn send_terminal_message(
     })
 }
 
+pub(super) struct SendAdmission {
+    row: Instance,
+    profile_identity: (u64, u64),
+    pub(super) pane: Option<crate::session::LegacyToolObservation>,
+    pub(super) live_pane: Option<crate::session::LegacyToolObservation>,
+}
+
+impl SendAdmission {
+    fn capture(row: Instance) -> anyhow::Result<Self> {
+        let storage = crate::session::Storage::open_reference(&row.source_profile)?;
+        let pane = row.capture_revival_target()?;
+        let live_pane = if pane
+            .as_ref()
+            .is_some_and(|target| target.state == crate::tmux::utils::PaneProbe::Alive)
+        {
+            let session = row.tmux_session()?;
+            let target =
+                session.live_pane_target_with_deadline(&crate::tmux::TmuxCommandDeadline::new())?;
+            Some(session.observe_input_pane(&target)?)
+        } else {
+            None
+        };
+        Ok(Self {
+            profile_identity: storage.bound_profile_identity()?,
+            pane: pane.map(|target| target.observation().clone()),
+            live_pane,
+            row,
+        })
+    }
+
+    pub(super) fn check(
+        &self,
+        native: &crate::server::session_store::NativeSessionStore,
+        row: &Instance,
+    ) -> anyhow::Result<()> {
+        self.check_identity(native, row, self.row.lifecycle_generation)?;
+        anyhow::ensure!(
+            self.row.conversation_state().matches(row),
+            crate::session::LifecycleReservationError::Superseded
+        );
+        self.check_launch_fields(row)
+    }
+
+    fn check_launch_fields(&self, row: &Instance) -> anyhow::Result<()> {
+        anyhow::ensure!(
+            self.row.tool == row.tool
+                && self.row.detect_as == row.detect_as
+                && self.row.command == row.command
+                && self.row.extra_args == row.extra_args
+                && self.row.agent_provider == row.agent_provider
+                && self.row.project_path == row.project_path
+                && self.row.is_sandboxed() == row.is_sandboxed(),
+            crate::session::LifecycleReservationError::Superseded
+        );
+        Ok(())
+    }
+
+    pub(super) fn check_after_hooks(
+        &self,
+        native: &crate::server::session_store::NativeSessionStore,
+        row: &Instance,
+        generation: u64,
+    ) -> anyhow::Result<()> {
+        self.check_identi
```

---

### Incident Patch 2: `fb45749c` (2026-12-18)
**Commit Message**: fix(acp): stop setsid and group descendants on runner and terminal teardown (#7349)

* fix(process): stop setsid descendants on supervisor teardown

Co-Authored-By: Claude Sonnet 5.5 <[REDACTED_EMAIL]>

* fix(acp): route supervisor stop through descendant-aware signalling

Co-Authored-By: Claude Sonnet 5.5 <[REDACTED_EMAIL]>

* fix(acp): kill the terminal child's process group on teardown

Co-Authored-By: Claude Sonnet 5.5 <[REDACTED_EMAIL]>

* fix(acp): disarm terminal group kill guard after the leader is reaped

Co-Authored-By: Claude Sonnet 5.5 <[REDACTED_EMAIL]>

* fix(process): give up on descendants that outlive SIGKILL

Co-Authored-By: Claude Sonnet 5.5 <[REDACTED_EMAIL]>

* fix(process): release unused descendant handle reservation after capture

Co-Authored-By: Claude Sonnet 5.5 <[REDACTED_EMAIL]>

* test(acp): bound runner waits and clean up failed escapee setup

Co-Authored-By: Claude Sonnet 5.5 <[REDACTED_EMAIL]>

* test(acp): observe group survival over a window and pass pid path as argument

Co-Authored-By: Claude Sonnet 5.5 <[REDACTED_EMAIL]>

* fix(acp): reap the terminal leader while draining its pipes

Draining to EOF before wait() hangs when a pipe holder exits o

**File**: `src/acp/runner_lifecycle.rs` (modified, +240/-15)
```diff
@@ -884,6 +884,8 @@ pub enum StopDecision {
 /// Runtime process-group signalling and exit proof.
 pub trait ProcessControl: Send + Sync + 'static {
     fn is_alive(&self, identity: RunnerIdentity) -> bool;
+    /// Snapshots the runner's descendants before anything can reparent them.
+    fn capture_stop(&self, _identity: RunnerIdentity) {}
     fn terminate_group(&self, identity: RunnerIdentity);
     fn kill_group(&self, identity: RunnerIdentity);
     fn forget(&self, identity: RunnerIdentity);
@@ -902,7 +904,7 @@ pub trait ProcessControl: Send + Sync + 'static {
 
 #[derive(Default)]
 pub struct SystemProcessControl {
-    guards: std::sync::Mutex<HashMap<RunnerIdentity, crate::process::RunnerProcessGuard>>,
+    guards: std::sync::Mutex<HashMap<RunnerIdentity, Arc<crate::process::RunnerProcessGuard>>>,
 }
 
 impl SystemProcessControl {
@@ -911,17 +913,20 @@ impl SystemProcessControl {
         identity: RunnerIdentity,
         action: impl FnOnce(&crate::process::RunnerProcessGuard) -> anyhow::Result<T>,
     ) -> anyhow::Result<T> {
-        let mut guards = self
-            .guards
-            .lock()
-            .map_err(|_| anyhow::anyhow!("runner guard lock poisoned"))?;
-        if let std::collections::hash_map::Entry::Vacant(entry) = guards.entry(identity) {
-            entry.insert(crate::process::RunnerProcessGuard::capture(
-                identity.pid,
-                identity.birth_fingerprint,
-            )?);
-        }
-        action(&guards[&identity])
+        let guard = {
+            let mut guards = self
+                .guards
+                .lock()
+                .map_err(|_| anyhow::anyhow!("runner guard lock poisoned"))?;
+            if let std::collections::hash_map::Entry::Vacant(entry) = guards.entry(identity) {
+                entry.insert(Arc::new(crate::process::RunnerProcessGuard::capture(
+                    identity.pid,
+                    identity.birth_fingerprint,
+                )?));
+            }
+            Arc::clone(&guards[&identity])
+        };
+        action(&guard)
     }
 }
 
@@ -930,18 +935,28 @@ impl ProcessControl for SystemProcessControl {
         if identity.pid == 0 {
             return false;
         }
-        self.with_guard(identity, |guard| guard.executing())
+        self.with_guard(identity, |guard| guard.stop_executing())
             .unwrap_or(true)
     }
 
+    fn capture_stop(&self, identity: RunnerIdentity) {
+        if identity.pid == 0 {
+            return;
+        }
+        let _ = self.with_guard(identity, |guard| {
+            guard.capture_stop();
+            Ok(())
+        });
+    }
+
     fn terminate_group(&self, identity: RunnerIdentity) {
-        if let Err(error) = self.with_guard(identity, |guard| guard.signal(libc::SIGTERM)) {
+        if let Err(error) = self.with_guard(identity, |guard| guard.signal_stop(libc::SIGTERM)) {
             tracing::warn!(pid = identity.pid, %error, "runner termination unproven");
         }
     }
 
     fn kill_group(&self, identity: RunnerIdentity) {
-        if let Err(error) = self.with_guard(identity, |guard| guard.signal(libc::SIGKILL)) {
+        if let Err(error) = self.with_guard(identity, |guard| guard.signal_stop(libc::SIGKILL)) {
             tracing::warn!(pid = identity.pid, %error, "runner termination unproven");
         }
     }
@@ -2070,6 +2085,216 @@ mod tests {
         RunnerIdentity::unattested(pid, generation)
     }
 
+    /// A runner shell with a `setsid` child running `setup` then blocking. Kills the child
+    /// on drop only while its birth identity still matches.
+    #[cfg(any(target_os = "linux", target_os = "macos"))]
+    struct Escapee {
+        runner: std::process::Child,
+        child: u32,
+        birth: crate::process::ProcessBirthIdentity,
+        id: RunnerIdentity,
+    }
+
+    /// Cleans up a half-started `Escapee` when setup panics before `Self` exists.
+    #[cfg(any(target_os = "linux", target_os = "macos"))]
+    struct SetupGuard {
+        runner: Option<std::process::Child>,
+        child: Option<u32>,
+    }
+
+    #[cfg(any(target_os = "linux", target_os = "macos"))]
+    impl Drop for SetupGuard {
+        fn drop(&mut self) {
+            if let Some(runner) = &mut self.runner {
+                let _ = runner.kill();
+                let _ = runner.wait();
+            }
+            if let Some(child) = self.child {
+                unsafe { libc::kill(child as i32, libc::SIGKILL) };
+            }
+        }
+    }
+
+    #[cfg(any(target_os = "linux", target_os = "macos"))]
+    impl Escapee {
+        fn spawn(setup: &str) -> Self {
+            use std::io::{BufRead, BufReader};
+            use std::os::unix::process::CommandExt;
+            use std::process::{Command, Stdio};
+            let mut guard = SetupGuard {
+                runner: None,
+                child: None,
+            };
+            let runner = Command::new("sh")
+                .arg("-c")
+                .a
```

**File**: `src/acp/supervisor/teardown.rs` (modified, +4/-0)
```diff
@@ -1077,6 +1077,9 @@ impl<S: BroadcastSink> Supervisor<S> {
                 }
                 drop(workers);
                 worker_registry::clear_restart_marker(session_id);
+                if let Some(identity) = identity {
+                    self.process_control.capture_stop(identity);
+                }
                 retire_registered_clients(&self.lifecycle, &lease).await;
                 let settlement = tear_down_lease(&*self.process_control, &lease, false).await;
                 self.settle_sweeping_if_owed(&lease, settlement).await;
@@ -1144,6 +1147,7 @@ impl<S: BroadcastSink> Supervisor<S> {
                 drop(workers);
                 worker_registry::clear_restart_marker(session_id);
                 if let Some(lease) = lease {
+                    self.process_control.capture_stop(identity);
                     retire_registered_clients(&self.lifecycle, &lease).await;
                     let settlement = tear_down_lease(&*self.process_control, &lease, false).await;
                     self.settle_sweeping_if_owed(&lease, settlement).await;
```

**File**: `src/acp/terminal_handler.rs` (modified, +152/-16)
```diff
@@ -5,6 +5,7 @@ use std::process::Stdio;
 use std::sync::Arc;
 
 use thiserror::Error;
+use tokio::io::AsyncReadExt;
 use tokio::process::Command;
 use tokio::sync::Mutex;
 use tracing::info;
@@ -101,7 +102,7 @@ impl TerminalManager {
             "terminal/create"
         );
 
-        let child = match sandbox {
+        let mut child = match sandbox {
             Some(s) => {
                 let runtime = crate::containers::get_container_runtime();
                 let binary = runtime.base.binary;
@@ -112,6 +113,8 @@ impl TerminalManager {
                     .stdout(Stdio::piped())
                     .stderr(Stdio::piped())
                     .kill_on_drop(true);
+                #[cfg(unix)]
+                cmd.process_group(0);
                 for (k, v) in &env.inherit {
                     cmd.env(k, v);
                 }
@@ -120,24 +123,49 @@ impl TerminalManager {
                 }
                 cmd.spawn()?
             }
-            None => Command::new(command)
-                .args(&args)
-                .current_dir(&cwd)
-                .stdin(Stdio::null())
-                .stdout(Stdio::piped())
-                .stderr(Stdio::piped())
-                // Kill the child if the prompt task is dropped on a
-                // force-stop / cancel-escalation worker teardown.
-                .kill_on_drop(true)
-                .spawn()?,
+            None => {
+                let mut cmd = Command::new(command);
+                cmd.args(&args)
+                    .current_dir(&cwd)
+                    .stdin(Stdio::null())
+                    .stdout(Stdio::piped())
+                    .stderr(Stdio::piped())
+                    .kill_on_drop(true);
+                #[cfg(unix)]
+                cmd.process_group(0);
+                cmd.spawn()?
+            }
         };
 
-        // Drain stdout, stderr, and wait() concurrently; sequential reads deadlock on a full pipe.
-        let raw = child.wait_with_output().await?;
+        // A dropped future (force-stop / cancel-escalation) must take the
+        // child's descendants down too; `kill_on_drop` only reaches the child.
+        let mut group = GroupKillGuard(child.id());
+        let (mut stdout, mut stderr) = (Vec::new(), Vec::new());
+        let (mut out_pipe, mut err_pipe) = (child.stdout.take(), child.stderr.take());
+        // Drain both pipes concurrently; sequential reads deadlock on a full pipe.
+        tokio::try_join!(
+            async {
+                match out_pipe.as_mut() {
+                    Some(p) => p.read_to_end(&mut stdout).await.map(drop),
+                    None => Ok(()),
+                }
+            },
+            async {
+                match err_pipe.as_mut() {
+                    Some(p) => p.read_to_end(&mut stderr).await.map(drop),
+                    None => Ok(()),
+                }
+            },
+        )?;
+        // An unreaped leader keeps its pgid reserved, so the guard stays safe until wait() returns.
+        let status = child.wait().await;
+        // Reaped: the pid may be recycled, so do not killpg it.
+        group.disarm();
+        let status = status?;
         let output = TerminalOutput {
-            stdout: String::from_utf8_lossy(&raw.stdout).into_owned(),
-            stderr: String::from_utf8_lossy(&raw.stderr).into_owned(),
-            exit_code: raw.status.code(),
+            stdout: String::from_utf8_lossy(&stdout).into_owned(),
+            stderr: String::from_utf8_lossy(&stderr).into_owned(),
+            exit_code: status.code(),
         };
 
         self.inner.lock().await.outputs.insert(id.clone(), output);
@@ -160,10 +188,118 @@ impl TerminalManager {
     }
 }
 
+/// SIGKILLs the child's process group on drop unless disarmed.
+struct GroupKillGuard(Option<u32>);
+
+impl GroupKillGuard {
+    fn disarm(&mut self) {
+        self.0 = None;
+    }
+}
+
+impl Drop for GroupKillGuard {
+    fn drop(&mut self) {
+        if let Some(pgid) = self.0 {
+            crate::process::worker::kill_process_group(pgid);
+        }
+    }
+}
+
 #[cfg(test)]
 mod tests {
     use super::*;
 
+    /// Dropping `create_and_run` must kill the command's descendants, not
+    /// only the command itself.
+    #[tokio::test]
+    async fn dropped_run_kills_descendants() {
+        let _env = crate::session::test_support::EnvGuard::read_lock();
+        let dir = tempfile::tempdir().unwrap();
+        let pidfile = dir.path().join("pid");
+        let script = r#"sleep 600 & echo $! > "$1"; wait"#.to_string();
+        let mgr = TerminalManager::new();
+        let cwd = dir.path().to_path_buf();
+        let path = pidfile.display().to_string();
+        let task = tokio::spawn(async move {
+            mgr.create_and_run(
+                "s-orphan",
+                "sh",
+                vec!["-c".into(), script, "sh".into(), path],
+                cwd,
+                None,
+            )
+            .await
+        });
+        
```

**File**: `src/process/mod.rs` (modified, +206/-1)
```diff
@@ -1747,8 +1747,24 @@ pub(crate) struct RunnerProcessGuard {
     members: parking_lot::Mutex<RunnerMembers>,
     #[cfg(target_os = "linux")]
     group_anchor: Option<platform::ProcessHandle>,
+    /// Descendants captured by the first supervisor stop signal; `None` until then.
+    #[cfg(any(target_os = "linux", target_os = "macos"))]
+    stop: parking_lot::Mutex<Option<StopState>>,
 }
 
+/// Descendants held across the TERM and KILL calls of one supervisor teardown.
+#[cfg(any(target_os = "linux", target_os = "macos"))]
+struct StopState {
+    descendants: Vec<Descendant>,
+    reservation: Option<HandleReservation<'static>>,
+    term_sent: bool,
+    killed_at: Option<Instant>,
+}
+
+/// How long a captured descendant may outlive SIGKILL before teardown gives up on it.
+#[cfg(any(target_os = "linux", target_os = "macos"))]
+const DESCENDANT_KILL_GRACE: Duration = Duration::from_secs(5);
+
 /// Upper bound on handles kept for escaped descendants.
 #[cfg(any(target_os = "linux", target_os = "macos"))]
 const MAX_DESCENDANT_HANDLES: usize = 256;
@@ -1787,6 +1803,14 @@ impl<'a> HandleReservation<'a> {
         });
         Self { granted, pool }
     }
+
+    /// Gives everything above `keep` back to the pool.
+    fn shrink_to(&mut self, keep: usize) {
+        let excess = self.granted.saturating_sub(keep);
+        self.pool
+            .fetch_sub(excess, std::sync::atomic::Ordering::SeqCst);
+        self.granted -= excess;
+    }
 }
 
 #[cfg(any(target_os = "linux", target_os = "macos"))]
@@ -1870,6 +1894,7 @@ impl RunnerProcessGuard {
                 members: parking_lot::Mutex::new(RunnerMembers::default()),
                 #[cfg(target_os = "linux")]
                 group_anchor,
+                stop: parking_lot::Mutex::new(None),
             };
             if !obsolete {
                 #[cfg(target_os = "linux")]
@@ -2001,6 +2026,116 @@ impl RunnerProcessGuard {
         runner_group_executing(self.pid)
     }
 
+    /// Whether the runner or a descendant captured by `signal_stop` still executes.
+    pub(crate) fn stop_executing(&self) -> anyhow::Result<bool> {
+        if self.executing()? {
+            return Ok(true);
+        }
+        #[cfg(any(target_os = "linux", target_os = "macos"))]
+        if let Some(state) = self.stop.lock().as_mut() {
+            let up = state
+                .descendants
+                .iter()
+                .any(|descendant| !descendant.handle.physically_exited().unwrap_or(false));
+            if up {
+                if state
+                    .killed_at
+                    .is_none_or(|at| at.elapsed() < DESCENDANT_KILL_GRACE)
+                {
+                    return Ok(true);
+                }
+                let pids: Vec<u32> = state
+                    .descendants
+                    .iter()
+                    .filter(|d| !d.handle.physically_exited().unwrap_or(false))
+                    .map(|d| d.pid)
+                    .collect();
+                tracing::warn!(
+                    target: "process.reap",
+                    pid = self.pid,
+                    descendants = ?pids,
+                    "captured descendant outlived SIGKILL"
+                );
+            }
+            // Keep the `Some` so a retry does not rescan.
+            state.descendants.clear();
+            state.reservation = None;
+        }
+        Ok(false)
+    }
+
+    /// Snapshots the runner's descendants once; later calls and `signal_stop` reuse it.
+    pub(crate) fn capture_stop(&self) {
+        #[cfg(any(target_os = "linux", target_os = "macos"))]
+        {
+            let mut stop = self.stop.lock();
+            if stop.is_some() {
+                return;
+            }
+            let mut reservation = HandleReservation::take(
+                &RESERVED_HANDLES,
+                MAX_DESCENDANT_HANDLES,
+                platform::descriptor_budget(),
+            );
+            let (descendants, unproven) =
+                discovery_or_incomplete(self.pid, self.capture_descendants(reservation.granted));
+            if unproven {
+                tracing::warn!(
+                    target: "process.reap",
+                    pid = self.pid,
+                    "some descendants could not be captured; a setsid child may survive"
+                );
+            }
+            reservation.shrink_to(descendants.len());
+            *stop = Some(StopState {
+                reservation: (!descendants.is_empty()).then_some(reservation),
+                descendants,
+                term_sent: false,
+                killed_at: None,
+            });
+        }
+    }
+
+    /// Signals the runner group and the descendants captured before the first signal, so a
+    /// `setsid` child dies with its runner. The group error is returned after both paths ran.
+    pub(crate) fn signal_stop(&self, signal: i32) -> anyhow::Result<()> {
+        #[cfg(any(target_os = "linux", target_os = "macos"))]
+        {
+      
```

---

### Incident Patch 3: `cd53e077` (2026-12-19)
**Commit Message**: fix(daemon): replace serve.token and other secret files atomically as 0600 (#7342)

* test(tui): pin the repo trust refusal for a skipped or unreviewable prompt

Co-Authored-By: Claude Sonnet 5.5 <[REDACTED_EMAIL]>

* test(e2e): assert passphrase login leaves no secret in debug.log

Co-Authored-By: Claude Sonnet 5.5 <[REDACTED_EMAIL]>

* test(runtime): pin owner-only creation, sandbox and diagnostics frames on the runtime stream

Co-Authored-By: Claude Sonnet 5.5 <[REDACTED_EMAIL]>

* test(push): pin subscribe endpoint validation, owner checks and 0600 key files

Co-Authored-By: Claude Sonnet 5.5 <[REDACTED_EMAIL]>

* test(login): pin the 429 lockout and 401 refusal of POST /api/login

Co-Authored-By: Claude Sonnet 5.5 <[REDACTED_EMAIL]>

* test(login): pin the IP and session lockouts of POST /api/login/elevate

Co-Authored-By: Claude Sonnet 5.5 <[REDACTED_EMAIL]>

* test(login): pin that an expired session or page ticket is not valid

Co-Authored-By: Claude Sonnet 5.5 <[REDACTED_EMAIL]>

* test(auth): pin that a locked IP is refused even with a valid bearer

Co-Authored-By: Claude Sonnet 5.5 <[REDACTED_EMAIL]>

* test(logging): pin owner-only mode on fresh and pre-existing log fil

**File**: `src/daemon/access_token.rs` (modified, +45/-12)
```diff
@@ -119,7 +119,15 @@ impl TokenManager {
 
         // Persist to disk
         if let Ok(app_dir) = crate::session::get_app_dir() {
-            write_secret_file(&app_dir.join("serve.token"), &new_token).await;
+            let path = app_dir.join("serve.token");
+            if let Err(error) = try_write_secret_file(&path, &new_token).await {
+                tracing::warn!(target: "auth.token", path = %path.display(), %error, "failed to persist rotated token; removing the stale file");
+                if let Err(error) = tokio::fs::remove_file(&path).await {
+                    if error.kind() != std::io::ErrorKind::NotFound {
+                        tracing::warn!(target: "auth.token", path = %path.display(), %error, "could not remove the stale token file");
+                    }
+                }
+            }
         }
 
         info!(
@@ -201,17 +209,27 @@ pub(crate) async fn write_secret_file(path: &std::path::Path, contents: &str) {
 
 #[cfg(unix)]
 async fn try_write_secret_file(path: &std::path::Path, contents: &str) -> std::io::Result<()> {
-    use tokio::io::AsyncWriteExt;
-    let mut file = tokio::fs::OpenOptions::new()
-        .write(true)
-        .create(true)
-        .truncate(true)
-        .mode(0o600)
-        .open(path)
-        .await?;
-    file.write_all(contents.as_bytes()).await?;
-    // write_all can return while the blocking write is still queued.
-    file.flush().await
+    let (dir, name) = path
+        .parent()
+        .zip(path.file_name())
+        .ok_or_else(|| std::io::Error::other("secret file path has no parent"))?;
+    let (dir, name, bytes) = (
+        dir.to_owned(),
+        name.to_owned(),
+        contents.as_bytes().to_vec(),
+    );
+    // A fresh 0600 inode keeps the new contents out of the old, looser file.
+    tokio::task::spawn_blocking(move || {
+        crate::session::replace_file_no_follow_as(
+            &dir,
+            std::path::Path::new(&name),
+            &bytes,
+            nix::sys::stat::Mode::from_bits_truncate(0o600),
+        )
+    })
+    .await
+    .map_err(std::io::Error::other)?
+    .map_err(|error| std::io::Error::other(format!("{error:#}")))
 }
 
 #[cfg(not(unix))]
@@ -345,6 +363,12 @@ mod tests {
         assert_eq!(mgr.validate(&current).await, (true, false));
     }
 
+    #[cfg(unix)]
+    fn mode(path: &std::path::Path) -> u32 {
+        use std::os::unix::fs::PermissionsExt;
+        std::fs::metadata(path).unwrap().permissions().mode() & 0o777
+    }
+
     #[tokio::test]
     async fn load_or_generate_token_is_stable_across_restarts_but_rotates_when_idle() {
         let dir = tempfile::tempdir().unwrap();
@@ -354,20 +378,29 @@ mod tests {
         // First start generates and persists a token.
         let first = load_or_generate_token_at(&path, day).await;
         assert!(is_valid_token_format(&first));
+        #[cfg(unix)]
+        assert_eq!(mode(&path), 0o600);
 
         // Reuse refreshes last use, rather than retaining the creation timestamp.
         let backdated = std::time::SystemTime::now() - std::time::Duration::from_secs(23 * 60 * 60);
         std::fs::File::open(&path)
             .unwrap()
             .set_modified(backdated)
             .unwrap();
+        #[cfg(unix)]
+        {
+            use std::os::unix::fs::PermissionsExt;
+            std::fs::set_permissions(&path, std::fs::Permissions::from_mode(0o644)).unwrap();
+        }
         let reused = load_or_generate_token_at(&path, day).await;
         assert_eq!(
             reused, first,
             "a restart within the window must reuse the token"
         );
         let refreshed = std::fs::metadata(&path).unwrap().modified().unwrap();
         assert!(refreshed > backdated, "reuse must refresh the mtime");
+        #[cfg(unix)]
+        assert_eq!(mode(&path), 0o600, "reuse must tighten a loosened file");
 
         // A zero window makes expiration independent of filesystem precision.
         let rotated = load_or_generate_token_at(&path, std::time::Duration::ZERO).await;
```

**File**: `src/logging.rs` (modified, +22/-0)
```diff
@@ -1166,6 +1166,28 @@ mod tests {
         }
     }
 
+    #[cfg(unix)]
+    #[test]
+    fn log_file_is_owner_only_whether_fresh_or_pre_existing() {
+        use std::os::unix::fs::PermissionsExt;
+        let tmp = tempfile::tempdir().unwrap();
+        let policy = RotationPolicy {
+            kind: RotationKind::Size,
+            max_size_bytes: 1 << 30,
+            keep_count: 2,
+        };
+        let fresh = tmp.path().join("fresh.log");
+        let existing = tmp.path().join("existing.log");
+        std::fs::write(&existing, b"old").unwrap();
+        std::fs::set_permissions(&existing, std::fs::Permissions::from_mode(0o644)).unwrap();
+
+        for path in [&fresh, &existing] {
+            let _w = SizeRotatingWriter::new(path.clone(), policy).unwrap();
+            let mode = std::fs::metadata(path).unwrap().permissions().mode() & 0o777;
+            assert_eq!(mode, 0o600, "{}", path.display());
+        }
+    }
+
     #[test]
     fn redact_strips_secret_values_and_keeps_keys() {
         let cases = [
```

**File**: `src/server/api/system.rs` (modified, +42/-0)
```diff
@@ -4815,4 +4815,46 @@ mod tests {
         assert_eq!(body["error"], "not_found");
         assert!(!profiles.join("fresh").exists());
     }
+
+    #[cfg(unix)]
+    async fn browse(
+        state: &Arc<AppState>,
+        path: &std::path::Path,
+        limit: Option<usize>,
+        show_hidden: bool,
+    ) -> (StatusCode, serde_json::Value) {
+        let query = BrowseQuery {
+            path: path.to_string_lossy().into_owned(),
+            limit,
+            filter: None,
+            show_hidden,
+        };
+        let response = browse_filesystem(State(state.clone()), axum::extract::Query(query))
+            .await
+            .into_response();
+        let status = response.status();
+        let body = to_bytes(response.into_body(), 1 << 20).await.unwrap();
+        (status, serde_json::from_slice(&body).unwrap())
+    }
+
+    #[cfg(unix)]
+    #[tokio::test]
+    #[serial_test::serial]
+    async fn browse_filesystem_refuses_paths_that_resolve_outside_home() {
+        let tmp = tempfile::TempDir::new().unwrap();
+        let root = tmp.path().canonicalize().unwrap();
+        let (home, outside) = (root.join("home"), root.join("outside"));
+        std::fs::create_dir(&home).unwrap();
+        std::fs::create_dir(&outside).unwrap();
+        std::os::unix::fs::symlink(&outside, home.join("escape")).unwrap();
+        let _home = crate::session::test_support::isolate_home(&home);
+        let state = crate::server::test_support::build_test_app_state(Vec::new());
+        for path in [outside, home.join("escape")] {
+            let (status, body) = browse(&state, &path, None, false).await;
+            assert_eq!(status, StatusCode::BAD_REQUEST, "{}", path.display());
+            assert_eq!(body["message"], "Path is outside the home directory");
+        }
+        let (status, _) = browse(&state, &home, None, false).await;
+        assert_eq!(status, StatusCode::OK);
+    }
 }
```

**File**: `src/server/auth.rs` (modified, +48/-0)
```diff
@@ -1314,6 +1314,54 @@ mod tests {
         }
     }
 
+    #[tokio::test]
+    #[serial_test::serial]
+    async fn a_locked_ip_is_refused_even_with_a_valid_bearer() {
+        use tower::ServiceExt;
+
+        let home = tempfile::tempdir().unwrap();
+        let _home = crate::session::test_support::isolate_app_dir_at(home.path());
+        let state = crate::server::test_support::build_test_app_state_with_policy_configured(
+            Vec::new(),
+            vec!["localhost".into()],
+            Vec::new(),
+            Some("secret-token".to_string()),
+            |_| {},
+        );
+        let app = axum::Router::new()
+            .route("/api/probe", axum::routing::get(|| async { "ok" }))
+            .layer(axum::middleware::from_fn_with_state(
+                state.clone(),
+                auth_middleware,
+            ));
+        let get =
+            || {
+                let mut request = Request::builder()
+                    .uri("/api/probe")
+                    .header("host", "localhost")
+                    .header("authorization", "Bearer secret-token")
+                    .body(axum::body::Body::empty())
+                    .unwrap();
+                request.extensions_mut().insert(ConnectInfo(
+                    super::super::peer::ConnectionPeer::Tcp("127.0.0.1:1234".parse().unwrap()),
+                ));
+                app.clone().oneshot(request)
+            };
+
+        assert_eq!(get().await.unwrap().status(), StatusCode::OK);
+        let ip = "127.0.0.1".parse().unwrap();
+        let budget = super::super::rate_limit::AuthBudget::Token;
+        state.rate_limiter.lock_for_test(ip, budget).await;
+        let res = get().await.unwrap();
+        assert_eq!(res.status(), StatusCode::TOO_MANY_REQUESTS);
+        let secs: u64 = res.headers()["retry-after"]
+            .to_str()
+            .unwrap()
+            .parse()
+            .unwrap();
+        assert!(secs > 0);
+    }
+
     #[tokio::test]
     #[serial_test::serial]
     async fn middleware_stamps_the_principal_of_each_credential() {
```

**File**: `src/server/login.rs` (modified, +154/-0)
```diff
@@ -1358,6 +1358,9 @@ pub fn extract_page_tickets(request: &axum::extract::Request) -> Vec<String> {
 #[cfg(test)]
 mod tests {
     use super::*;
+    use base64::engine::general_purpose::URL_SAFE_NO_PAD;
+    use base64::Engine;
+    use std::net::IpAddr;
 
     fn binding(byte: u8) -> Vec<u8> {
         vec![byte; BINDING_SECRET_BYTES]
@@ -1490,6 +1493,157 @@ mod tests {
         assert!(!mgr.sessions.read().await.contains_key(&id));
     }
 
+    const PEER_IP: [u8; 4] = [127, 0, 0, 1];
+
+    async fn post_json(
+        state: &Arc<AppState>,
+        path: &str,
+        session: Option<(&str, &[u8])>,
+        body: serde_json::Value,
+    ) -> axum::response::Response {
+        use tower::ServiceExt;
+        let mut req = axum::http::Request::builder()
+            .method("POST")
+            .uri(path)
+            .header("host", "localhost")
+            .header("origin", "http://localhost")
+            .header("content-type", "application/json");
+        if let Some((id, secret)) = session {
+            req = req
+                .header("cookie", format!("aoe_session={id}"))
+                .header("x-aoe-device-binding", URL_SAFE_NO_PAD.encode(secret));
+        }
+        let mut req = req.body(axum::body::Body::from(body.to_string())).unwrap();
+        req.extensions_mut()
+            .insert(ConnectInfo(crate::server::peer::ConnectionPeer::Tcp(
+                SocketAddr::from((PEER_IP, 5555)),
+            )));
+        crate::server::test_support::build_router_for_test(state.clone())
+            .oneshot(req)
+            .await
+            .unwrap()
+    }
+
+    fn login_state() -> Arc<AppState> {
+        crate::server::test_support::build_test_app_state_with_policy_configured(
+            Vec::new(),
+            vec!["localhost".to_string()],
+            vec!["http://localhost".to_string()],
+            None,
+            |state| state.login_manager = Arc::new(LoginManager::new(Some("pw"))),
+        )
+    }
+
+    async fn error_code(res: axum::response::Response) -> String {
+        let bytes = axum::body::to_bytes(res.into_body(), usize::MAX)
+            .await
+            .unwrap();
+        let json: serde_json::Value = serde_json::from_slice(&bytes).unwrap();
+        json["error"].as_str().unwrap().to_string()
+    }
+
+    fn retry_after(res: &axum::response::Response) -> u64 {
+        res.headers()["retry-after"]
+            .to_str()
+            .unwrap()
+            .parse()
+            .unwrap()
+    }
+
+    #[tokio::test]
+    #[serial_test::serial]
+    async fn login_refuses_a_locked_ip_even_with_the_right_passphrase() {
+        let _home = crate::session::test_support::isolate_app_dir();
+        use crate::server::rate_limit::AuthBudget;
+        let state = login_state();
+        let body = |pw: &str| {
+            serde_json::json!({
+                "passphrase": pw,
+                "device_binding_secret": URL_SAFE_NO_PAD.encode(binding(1)),
+            })
+        };
+
+        let res = post_json(&state, "/api/login", None, body("wrong")).await;
+        assert_eq!(res.status(), StatusCode::UNAUTHORIZED);
+        assert_eq!(error_code(res).await, "unauthorized");
+
+        let ip = IpAddr::from(PEER_IP);
+        state
+            .rate_limiter
+            .lock_for_test(ip, AuthBudget::Passphrase)
+            .await;
+        let res = post_json(&state, "/api/login", None, body("pw")).await;
+        assert_eq!(res.status(), StatusCode::TOO_MANY_REQUESTS);
+        assert!(retry_after(&res) > 0);
+        assert_eq!(error_code(res).await, "rate_limited");
+    }
+
+    #[tokio::test]
+    #[serial_test::serial]
+    async fn elevate_refuses_a_locked_ip_or_session_even_with_the_right_passphrase() {
+        let _home = crate::session::test_support::isolate_app_dir();
+        use crate::server::rate_limit::AuthBudget;
+        let secret = binding(2);
+        let elevate = |state: Arc<AppState>, id: String, pw: &'static str| {
+            let secret = secret.clone();
+            async move {
+                let body = serde_json::json!({ "passphrase": pw });
+                post_json(&state, "/api/login/elevate", Some((&id, &secret)), body).await
+            }
+        };
+
+        let state = login_state();
+        let id = session(&state.login_manager, &secret).await;
+        let res = elevate(state, id, "wrong").await;
+        assert_eq!(res.status(), StatusCode::UNAUTHORIZED);
+        assert_eq!(error_code(res).await, "unauthorized");
+
+        for session_lock in [false, true] {
+            let state = login_state();
+            let id = session(&state.login_manager, &secret).await;
+            if session_lock {
+                for _ in 0..MAX_ELEVATION_FAILURES {
+                    state.login_manager.record_elevation_failure(&id).await;
+                }
+            } else {
+                let ip = IpAddr::from(PEER_IP);
+                state
+                    .rate_limiter
+                  
```

**File**: `src/server/push.rs` (modified, +102/-0)
```diff
@@ -2293,4 +2293,106 @@ mod tests {
             &inst
         ));
     }
+
+    fn push_test_state(dir: &Path) -> Arc<AppState> {
+        let push = Arc::new(PushState::init(dir).unwrap());
+        crate::server::test_support::build_test_app_state_configured(Vec::new(), |state| {
+            state.push = Some(push);
+            state.read_only = false;
+        })
+    }
+
+    async fn subscribe_as_first_owner(state: &Arc<AppState>, endpoint: &str) -> StatusCode {
+        let body = SubscribeBody {
+            endpoint: endpoint.into(),
+            keys: SubscribeKeys {
+                p256dh: "key".into(),
+                auth: "auth".into(),
+            },
+        };
+        let result = subscribe(
+            State(state.clone()),
+            super::super::peer::ConnectionPeer::Tcp("127.0.0.1:9".parse().unwrap()),
+            Some(Extension(AuthenticatedTokenHash([1; 32]))),
+            None,
+            HeaderMap::new(),
+            Ok(Json(body)),
+        )
+        .await;
+        result.unwrap_or_else(|response| response.status())
+    }
+
+    #[tokio::test]
+    #[serial_test::serial]
+    async fn subscribe_refuses_endpoints_that_are_not_public_https() {
+        let _home = crate::session::test_support::isolate_app_dir();
+        let tmp = tempfile::tempdir().unwrap();
+        let state = push_test_state(tmp.path());
+        for endpoint in [
+            "http://push.example/x",
+            "https://127.0.0.1/x",
+            "https://[::1]/x",
+        ] {
+            let status = subscribe_as_first_owner(&state, endpoint).await;
+            assert_eq!(status, StatusCode::BAD_REQUEST, "{endpoint}");
+        }
+        let accepted =
+            subscribe_as_first_owner(&state, "https://fcm.googleapis.com/fcm/send/x").await;
+        assert_eq!(accepted, StatusCode::NO_CONTENT);
+    }
+
+    #[tokio::test]
+    #[serial_test::serial]
+    async fn another_owner_cannot_test_a_subscription() {
+        let _home = crate::session::test_support::isolate_app_dir();
+        let tmp = tempfile::tempdir().unwrap();
+        let state = push_test_state(tmp.path());
+        let endpoint = "https://fcm.googleapis.com/fcm/send/x";
+        assert_eq!(
+            subscribe_as_first_owner(&state, endpoint).await,
+            StatusCode::NO_CONTENT
+        );
+        let stranger = || Some(Extension(AuthenticatedTokenHash([2; 32])));
+        let body = || {
+            Ok(Json(EndpointBody {
+                endpoint: endpoint.into(),
+            }))
+        };
+        let tested = test(State(state.clone()), stranger(), body()).await;
+        assert_eq!(tested.err().unwrap().status(), StatusCode::FORBIDDEN);
+        let push = state.push.as_ref().unwrap();
+        assert!(push.store.get(endpoint).await.is_some());
+    }
+
+    #[cfg(unix)]
+    #[tokio::test]
+    async fn vapid_key_and_subscription_store_are_written_owner_only() {
+        use std::os::unix::fs::PermissionsExt;
+        let tmp = tempfile::tempdir().unwrap();
+        let vapid = tmp.path().join("push.vapid.json");
+        let subs = tmp.path().join("push.subscriptions.json");
+        for stale in ["push.vapid.json.tmp", "push.subscriptions.json.tmp"] {
+            let stale = tmp.path().join(stale);
+            std::fs::write(&stale, "").unwrap();
+            std::fs::set_permissions(&stale, std::fs::Permissions::from_mode(0o644)).unwrap();
+        }
+        VapidKeypair::load_or_generate(&vapid).unwrap();
+        let store = SubscriptionStore::load_or_empty(subs.clone());
+        let sub = Subscription {
+            endpoint: "https://push.example/abc".into(),
+            p256dh: "pk".into(),
+            auth: "auth".into(),
+            owner_token_hash: [1u8; 32],
+            user_agent: "UA".into(),
+            created_at: Timestamp::now(),
+            generation: 0,
+            origin: "http://localhost:8080".into(),
+            client: None,
+        };
+        store.upsert(sub).await.unwrap();
+        for path in [vapid, subs] {
+            let mode = std::fs::metadata(&path).unwrap().permissions().mode();
+            assert_eq!(mode & 0o777, 0o600, "{}", path.display());
+        }
+    }
 }
```

**File**: `src/server/runtime.rs` (modified, +136/-0)
```diff
@@ -1248,6 +1248,142 @@ mod tests {
         }
     }
 
+    #[cfg(unix)]
+    async fn report_degraded(state: &Arc<AppState>, tag: &str) {
+        *state.canonical_health.write().await = RuntimeHealth::Degraded {
+            code: crate::daemon::ReloadFailureCode::ProfileData,
+            profiles: vec![tag.into()],
+        };
+        *state.canonical_diagnostics.write().unwrap() = vec![crate::daemon::OwnerLoadDiagnostic {
+            path: format!("/{tag}"),
+            message: tag.into(),
+        }];
+        state
+            .runtime
+            .publish_creation_progress(vec![CreationProgress {
+                session_id: "s".into(),
+                request_key: None,
+                title: tag.into(),
+                profile: "test".into(),
+                phase: crate::daemon::CreationPhase::CreateHooks,
+                command: None,
+                output: vec!["HOOK_SECRET".into()],
+                cancelled: false,
+            }]);
+        state
+            .runtime
+            .sandbox_progress
+            .send_replace(vec![crate::daemon::SandboxProgress {
+                operation_id: tag.into(),
+                session_id: "s".into(),
+                profile: "test".into(),
+                activity: tag.into(),
+            }]);
+        state.runtime.publish(state).await.unwrap();
+    }
+
+    #[cfg(unix)]
+    async fn next_runtime_frame(
+        ws: &mut tokio_tungstenite::WebSocketStream<tokio::net::UnixStream>,
+    ) -> RuntimeFrame {
+        use futures_util::StreamExt;
+        use tokio_tungstenite::tungstenite::Message as Wire;
+        tokio::time::timeout(Duration::from_secs(10), async {
+            loop {
+                match ws.next().await {
+                    Some(Ok(Wire::Text(text))) => {
+                        return serde_json::from_str(text.as_str()).unwrap()
+                    }
+                    Some(Ok(_)) => {}
+                    other => panic!("runtime stream ended: {other:?}"),
+                }
+            }
+        })
+        .await
+        .expect("runtime frame before deadline")
+    }
+
+    #[cfg(unix)]
+    #[tokio::test]
+    #[serial_test::serial]
+    async fn runtime_ws_sends_progress_and_owner_diagnostics_only_to_the_local_owner() {
+        let _home = crate::session::test_support::isolate_app_dir();
+        let app = crate::session::get_app_dir()
+            .unwrap()
+            .canonicalize()
+            .unwrap();
+        for (n, owner) in [false, true].into_iter().enumerate() {
+            let state = crate::server::test_support::build_test_app_state(Vec::new());
+            report_degraded(&state, "initial").await;
+            let mut router = axum::Router::new()
+                .route("/api/runtime/ws", axum::routing::get(runtime_ws))
+                .with_state(state.clone());
+            if owner {
+                router = router.layer(Extension(Principal::LocalPeer {
+                    uid: nix::unistd::geteuid().as_raw(),
+                }));
+            }
+            let socket = app.join(format!("daemon/rt{n}.sock"));
+            let server =
+                crate::server::test_support::serve_owner_router_for_test(&socket, router).await;
+            let stream = tokio::net::UnixStream::connect(&socket).await.unwrap();
+            let (mut ws, _) =
+                tokio_tungstenite::client_async("ws://localhost/api/runtime/ws", stream)
+                    .await
+                    .unwrap();
+            let mut seen = Vec::new();
+            // Each round leaves a leaked watch frame ready beside the Snapshot, and select picks
+            // at random, so a missing guard slips through all rounds with chance (1/4)^rounds.
+            let tags = std::iter::once(None).chain(('a'..='h').map(|c| Some(c.to_string())));
+            for tag in tags {
+                if let Some(tag) = &tag {
+                    report_degraded(&state, tag).await;
+                }
+                loop {
+                    let frame = next_runtime_frame(&mut ws).await;
+                    let barrier = matches!(frame, RuntimeFrame::Snapshot(_));
+                    seen.push(frame);
+                    if barrier {
+                        break;
+                    }
+                }
+            }
+            // Initial owner frames carry "initial"; only a live update carries the last tag.
+            let live = |seen: &[RuntimeFrame]| {
+                let mut live = [false; 3];
+                for frame in seen {
+                    match frame {
+                        RuntimeFrame::Creation(p) => live[0] |= p[0].title == "h",
+                        RuntimeFrame::Sandbox { progress, .. } => {
+                            live[1] |= progress[0].activity == "h"
+                        }
+                        RuntimeFrame::OwnerDiagnostics { diagnostics, .. } => {
+                            live[2] |= diagnostics[0].message == "h"
+                        }
+
```

**File**: `src/server/startup.rs` (modified, +6/-0)
```diff
@@ -2220,6 +2220,12 @@ mod tests {
 
         sync_passphrase_file(&path, Some("hunter2")).await;
         assert_eq!(std::fs::read_to_string(&path).unwrap(), "hunter2");
+        #[cfg(unix)]
+        {
+            use std::os::unix::fs::PermissionsExt;
+            let mode = std::fs::metadata(&path).unwrap().permissions().mode() & 0o777;
+            assert_eq!(mode, 0o600);
+        }
 
         sync_passphrase_file(&path, None).await;
         assert!(!path.exists());
```

#### Recent Merged Pull Requests:
- **PR #7444** (2026-12-19): ci: fetch Node and kache with curl (@njbrake)
- **PR #7443** (2026-12-19): ci: leave checkout room for its own retry (@njbrake)
- **PR #7442** (2026-12-19): ci: retry stalled git steps after 60 seconds (@njbrake)
- **PR #7441** (2026-12-19): fix(status): match Claude's Bypass Permissions warning only while it is open (@njbrake)
- **PR #7440** (2026-12-19): fix(status): report a dead pane as an error behind a viewer and in captures (@njbrake)
- **PR #7437** (2026-12-19): fix(server): mark a session list that omits Sessions it couldn't read (@njbrake)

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

## X. session): preserve terminal input ownership

**RULE**:
When implementing operations in `aoe-daemon-client/src/wire.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in agent-of-empires/agent-of-empires. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `a65a96bb`: session): preserve terminal input ownership. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `aoe-daemon-client/src/wire.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
    /// Physical pane confirmed by Ensure, independent of foreground recovery.
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub input_pane: Option<crate::LegacyToolObservation>,
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `a65a96bb` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

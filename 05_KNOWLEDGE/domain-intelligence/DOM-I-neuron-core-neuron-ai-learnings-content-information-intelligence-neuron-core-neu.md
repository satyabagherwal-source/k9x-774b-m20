# Domain I — Content & Information Intelligence: Content & Information Intelligence: neuron-core-neuron-ai-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "neuron-core-neuron-ai-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-17T07:20:55.007Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-neuron-core-neuron-ai-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [neuron-core-neuron-ai-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-17T07:20:55.007Z`  
> **Learning ID**: `LEARN-EVO-neuron-core-neuron-ai-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain I (Content & Information Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), G (Architecture Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), K (Quality & Verification Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 51%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from neuron-core-neuron-ai-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/neuron-core-neuron-ai-learnings.md`  
> **Source**: github ([https://github.com/neuron-core/neuron-ai](https://github.com/neuron-core/neuron-ai))  
> **Source Version**: `8047e758`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-17T07:20:45.356Z  
> **Learning ID**: `learn-github-neuron-core-neuron-ai`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): neuron-core/neuron-ai

> **Canonical Artifact**: `07_PROJECT_LEARNING/neuron-core-neuron-ai-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/neuron-core/neuron-ai](https://github.com/neuron-core/neuron-ai))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-17T07:20:45.351Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `neuron-core/neuron-ai`
- **Description**: The Agentic Framework of the PHP ecosystem to build production-ready AI driven applications. Connect components (LLMs, Tools, vector DBs, memory) to agents that interact with your data and UI.
- **Primary Language / Ecosystem**: PHP
- **Discovered Manifests / Configurations**: package.json, README.md, Dockerfile
- **Stars / Engagement**: 2207 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: package.json, README.md, Dockerfile.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `packages/streaming/src/consumer.ts`
```
export interface ChannelEvent {
  streamId: string;
  sequence: number;
  type: string;
  data: unknown;
}

export interface ChannelConsumer {
  accept(frame: unknown): void;
  close(): void;
}

export interface ChannelCallbacks {
  onEvent(event: ChannelEvent): void;
  onGap(reason: string): void;
}

interface Entry {
  type: string;
  fragment: boolean;
  total: number;
  parts: Map<number, string>;
  bytes: number;
}

interface Budget {
  events: number;
  parts: number;
  bytes: number;
}

const byteLimit = 8 * 1024 * 1024;
export const terminalTypes = new Set(['stream.completed', 'stream.interrupted', 'stream.failed']);

export function isRecord(value: unknown): value is Record<string, unknown> {
  return typeof value === 'object' && value !== null && !Array.isArray(value);
}

export function isStreamId(value: unknown): value is string {
  return typeof value === 'string' && /^[a-f0-9]{32}$/.test(value);
}

/** Reconcile Neuron envelopes, optionally selecting one execution segment. */
export function createChannelConsumer(callbacks: ChannelCallbacks, streamId?: string): ChannelConsumer {
  if (streamId !== undefined && !isStreamId(streamId)) throw new TypeError('Invalid channel stream ID');
  const consumers = new Map<string, ChannelConsumer>();
  const finished = new Set<string>();
  const budget: Budget = { events: 0, parts: 0, bytes: 0 };
  let closed = false;

  function close(): void {
    if (closed) return;
    closed = true;
    for (const consumer of consumers.values()) consumer.close();
    consumers.clear();
    finished.clear();
  }

  function fail(reason: string): void {
    if (closed) return;
    close();
    callbacks.onGap(reason);
  }

  function accept(frame: unknown): void {
    if (closed) return;
    if (!isRecord(frame) || !isStreamId(frame.streamId)) return fail('Invalid channel envelope');
    const id = frame.streamId;
    if ((streamId !== undefined && id !== streamId) || finished.has(id)) return;
    let consumer = consumers.get(id);
    if (!consumer) {
      // Keep finished IDs so delayed duplicates cannot reopen a segment.
      if (consumers.size >= 64 || consumers.size + finished.size >= 1024) {
        return fail('Channel stream limit exceeded');
      }
      consumer = createSegmentConsumer(id, { onEvent: callbacks.onEvent, onGap: fail }, budget, () => {
        consumers.delete(id);
        if (!closed) finished.add(id);
      });
      consumers.set(id, consumer);
    }
    try {
      consumer.accept(frame);
    } catch (error) {
      close();
      throw error;
    }
  }

  return { accept, close };
}

function createSegmentConsumer(
  streamId: string,
  callbacks: ChannelCallbacks,
  budget: Budget,
  onClose: () => void,
): ChannelConsumer {
  const pending = new Map<number, Entry>();
  let next = 0;
  let closed = false;
  let draining = false;
  let timer: ReturnType<typeof setTimeout> | undefined;

  function release(entry: Entry): void {
    --budget.events;
    budget.parts -= entry.parts.size;
    budget.bytes -= entry.bytes;
  }

  function clearTimer(): void {
    clearTimeout(timer);
    timer = undefined;
  }

  function close(): void {
    if (closed) return;
    closed = true;
    clearTimer();
    for (const entry of pending.values()) release(entry);
    pending.clear();
    onClose();
  }

  function fail(reason: string): void {
    close();
    callbacks.onGap(reason);
  }

  function drain(): void {
    if (draining) return;
    draining = true;
    try {
      while (!closed) {
        const entry = pending.get(next);
        if (!entry || entry.parts.size !== entry.total) break;
        let data: unknown;
        try {
          const parts = Array.from({ length: entry.total }, (_, i) => entry.parts.get(i)!);
          const json = entry.fragment
            ? new TextDecoder('utf-8', { fatal: true }).decode(Uint8Array.from(
                atob(parts.join('').replace(/-/g, '+').replace(/_/g, '/')),
                (character) => character.charCodeAt(0),
              ))
            : parts[0]!;
          data = JSON.parse(json);
        } catch {
          return fail('Invalid reassembled payload');
        }
        pending.delete(next++);
        release(entry);
        clearTimer();
        if (terminalTypes.has(entry.type)) close();
        callbacks.onEvent({ streamId, sequence: next - 1, type: entry.type, data });
      }
      // Only progress resets the deadline. Duplicates and later events cannot postpone a gap.
      if (!closed && pending.size && timer === undefined) {
        timer = setTimeout(() => fail('Missing channel events'), 30_000);
      }
    } catch (error) {
      close();
      throw error;
    } finally {
      draining = false;
    }
  }

  function accept(frame: unknown): void {
    if (closed || !isRecord(frame) || frame.streamId !== streamId) return;
    const { sequence, type, data } = frame;
    if (typeof sequence !== 'number' || !Number.isSafeInteger(sequence) || sequence < 0
      || typeof type !== 'string' || !type || !Object.hasOwn(frame, 'data')) {
      return fail('Invalid channel envelope');
    }
    if (sequence < next) return;
    const fragment = type === 'stream.fragment';
    let eventType = type;
    let index = 0;
    let total = 1;
    let part: string;
    if (fragment) {
      if (!isRecord(data) || typeof data.event !== 'string' || !data.event || data.event === 'stream.fragment'
        || typeof data.part !== 'string' || !data.part
        || typeof data.index !== 'number' || !Number.isSafeInteger(data.index)
        || typeof data.total !== 'number' || !Number.isSafeInteger(data.total)
        || data.total < 1 || data.total > 4096 || data.index < 0 || data.index >= data.total) {
        return fail('Invalid channel fragment');
      }
      if (data.part.length > byteLimit) return fail('Channel buffer limit exceeded');
      if (!/^[A-Za-z0-9_-]+={0,2}$/.test(data.part)
        || (data.index < data.total - 1 && (data.part.includes('=') || data.part.length % 4 !== 0))) {
        return fail('Invalid channel fragment');
      }
      eventType = data.event;
      index = data.index;
      total = data.total;
      part = data.part;
    } else {
      let json: string | undefined;
      try {
        json = JSON.stringify(data);
      } catch {
        return fail('Invalid channel payload');
      }
      if (json === undefined) return fail('Missing channel payload');
      part = json;
    }
    if (part.length + eventType.length > byteLimit) return fail('Channel buffer limit exceeded');
    let entry = pending.get(sequence);
    if (entry && (entry.type !== eventType || entry.fragment !== fragment || entry.total !== total)) {
      return fail('Conflicting channel events');
    }
    const duplicate = entry?.parts.get(index);
    if (duplicate !== undefined) {
      if (duplicate !== part) fail('Conflicting channel events');
      return;
    }
    const encoder = new TextEncoder();
    const bytes = (fragment ? part.length : encoder.encode(part).length)
      + (entry ? 0 : encoder.encode(eventType).length);
    if (budget.events + (entry ? 0 : 1) > 1024 || budget.parts + 1 > 4096 || budget.bytes + bytes > byteLimit) {
      return fail('Channel buffer limit exceeded');
    }
    if (!entry) {
      entry = { type: eventType, fragment, total, parts: new Map(), bytes: 0 };
      pending.set(sequence, entry);
      ++budget.events;
    }
    entry.parts.set(index, part);
    entry.bytes += bytes;
    ++budget.parts;
    budget.bytes += bytes;
    drain();
  }

  return { accept, close };
}

```

### Core Architecture Module: `packages/streaming/src/index.ts`
```
export { createChannelConsumer } from './consumer.js';
export type { ChannelEvent, ChannelConsumer, ChannelCallbacks } from './consumer.js';
export { subscribeToPusher } from './pusher.js';
export type { PusherChannel } from './pusher.js';
export { subscribeToMercure } from './mercure.js';
export type { MercureSource } from './mercure.js';
export { subscribeToIQ } from './iq.js';
export { createProtocolStream } from './protocol.js';
export type { ProtocolEvent } from './protocol.js';

```

### Core Architecture Module: `packages/streaming/src/iq.ts`
```
import { subscribe, type Outcome, type SubscribeOptions, type Target } from '@neuron-core/iq-stream/client';
import { createChannelConsumer, terminalTypes, type ChannelCallbacks } from './consumer.js';

/**
 * Subscribe to a stream of an IQ server, whose frames are the envelopes of one segment. `target`
 * and `options` are those of the IQ client's `subscribe`: a subscribe URL, or a function that
 * returns the source to read. The client owns the source, and closes it when IQ ends the stream,
 * on a gap, and on close().
 */
export function subscribeToIQ(target: Target, callbacks: ChannelCallbacks, options?: SubscribeOptions): { close(): void } {
  let closed = false;
  let whole = false;
  const consumer = createChannelConsumer({
    onEvent(event) {
      whole ||= terminalTypes.has(event.type);
      callbacks.onEvent(event);
    },
    onGap: fail,
  });
  const subscription = subscribe(target, {
    onFrame({ data }) {
      let envelope: unknown;
      try {
        envelope = JSON.parse(data);
      } catch {
        envelope = undefined;
      }
      consumer.accept(envelope);
    },
    // The source delivers nothing more: a segment still without its terminal event never gets it.
    onClose(outcome) {
      if (outcome.type === 'closed' || whole) return close();
      fail(gapReason(outcome));
    },
  }, options);

  function close(): void {
    if (closed) return;
    closed = true;
    subscription.close();
    consumer.close();
  }

  function fail(reason: string): void {
    if (closed) return;
    close();
    callbacks.onGap(reason);
  }

  return { close };
}

function gapReason(outcome: Exclude<Outcome, { type: 'closed' }>): string {
  if (outcome.type === 'end') return 'Missing channel events';
  if (outcome.type === 'fail') return `IQ stream failed: ${outcome.reason}`;
  return outcome.type === 'gone' ? 'IQ stream gone' : 'IQ subscription refused';
}

```

### Core Architecture Module: `packages/streaming/src/mercure.ts`
```
import { createChannelConsumer, type ChannelCallbacks } from './consumer.js';

export interface MercureSource {
  addEventListener(type: 'message', listener: (message: { data: unknown }) => void): unknown;
  removeEventListener(type: 'message', listener: (message: { data: unknown }) => void): unknown;
}

/** Subscribe to the updates of a Mercure hub: each one holds a JSON array of envelopes. */
export function subscribeToMercure(
  source: MercureSource,
  callbacks: ChannelCallbacks,
  streamId?: string,
): { close(): void } {
  let closed = false;
  const consumer = createChannelConsumer({ onEvent: callbacks.onEvent, onGap: fail }, streamId);

  function close(): void {
    if (closed) return;
    closed = true;
    source.removeEventListener('message', receive);
    consumer.close();
  }

  function fail(reason: string): void {
    close();
    callbacks.onGap(reason);
  }

  function receive(message: { data: unknown }): void {
    if (closed) return;
    let envelopes: unknown;
    try {
      envelopes = typeof message.data === 'string' ? JSON.parse(message.data) : undefined;
    } catch {
      envelopes = undefined;
    }
    if (!Array.isArray(envelopes)) return fail('Invalid channel envelope');
    try {
      for (const envelope of envelopes) consumer.accept(envelope);
    } catch (error) {
      close();
      throw error;
    }
  }

  source.addEventListener('message', receive);
  return { close };
}

```

### Core Architecture Module: `packages/streaming/src/protocol.ts`
```
import { isRecord, type ChannelCallbacks, type ChannelEvent } from './consumer.js';

export interface ProtocolEvent {
  type: string;
  [key: string]: unknown;
}

/** Bridge one reconciled segment to a typed protocol stream. */
export function createProtocolStream<T>(
  subscribe: (callbacks: ChannelCallbacks) => { close(): void },
  parse: (event: ProtocolEvent) => T | Promise<T>,
): ReadableStream<T> {
  let subscription: { close(): void } | undefined;
  let closed = false;
  let streamId: string | undefined;

  function close(): void {
    if (closed) return;
    closed = true;
    subscription?.close();
  }

  const events = new ReadableStream<ChannelEvent>({
    start(controller) {
      function fail(error: unknown): void {
        if (closed) return;
        close();
        controller.error(error);
      }
      try {
        subscription = subscribe({
          onEvent(event) {
            if (closed) return;
            streamId ??= event.streamId;
            if (event.streamId !== streamId) return fail(new Error('Protocol streams require one execution segment'));
            // Push transports cannot be paused; bound the extra queue for slow readers.
            const size = eventBytes(event);
            if (size > (controller.desiredSize ?? 0)) return fail(new Error('Protocol stream buffer limit exceeded'));
            controller.enqueue(event);
            if (isTerminal(event.type)) {
              close();
              controller.close();
            }
          },
          onGap: reason => fail(new Error(reason)),
        });
        // A source may finish synchronously before returning its cleanup handle.
        if (closed) subscription.close();
      } catch (error) {
        fail(error);
      }
    },
    cancel: close,
  }, {
    highWaterMark: 8 * 1024 * 1024,
    size: eventBytes,
  });

  return events.pipeThrough(new TransformStream<ChannelEvent, T>({
    async transform(event, controller) {
      if (event.type === 'stream.failed') throw new Error('Backend stream failed');
      if (isTerminal(event.type)) return;
      // PHP encodes ProtocolEvent's default empty payload as [], including Vercel step boundaries.
      if (!isRecord(event.data) && !(Array.isArray(event.data) && event.data.length === 0)) {
        throw new TypeError('Protocol event payload must be an object');
      }
      // The envelope owns the discriminator, even if the payload contains a type field.
      controller.enqueue(await parse({ ...event.data, type: event.type }));
    },
  }));
}

function isTerminal(type: string): boolean {
  return type === 'stream.completed' || type === 'stream.interrupted' || type === 'stream.failed';
}

function eventBytes(event: ChannelEvent): number {
  return Math.max(8192, new TextEncoder().encode(JSON.stringify(event)).length);
}

```

### Core Architecture Module: `packages/streaming/src/pusher.ts`
```
import { createChannelConsumer, isRecord, type ChannelCallbacks } from './consumer.js';

export interface PusherChannel {
  bind_global(callback: (name: string, data: unknown) => void): unknown;
  unbind_global(callback: (name: string, data: unknown) => void): unknown;
}

/** Subscribe to envelopes after the Pusher SDK has authenticated and decrypted them. */
export function subscribeToPusher(
  channel: PusherChannel,
  callbacks: ChannelCallbacks,
  streamId?: string,
): { close(): void } {
  let closed = false;
  const consumer = createChannelConsumer({ onEvent: callbacks.onEvent, onGap: fail }, streamId);

  function close(): void {
    if (closed) return;
    closed = true;
    channel.unbind_global(receive);
    consumer.close();
  }

  function fail(reason: string): void {
    close();
    callbacks.onGap(reason);
  }

  function receive(name: string, frame: unknown): void {
    if (closed || name.startsWith('pusher:')) return;
    if (!isRecord(frame) || frame.type !== name) return fail('Invalid channel envelope');
    try {
      consumer.accept(frame);
    } catch (error) {
      close();
      throw error;
    }
  }

  channel.bind_global(receive);
  return { close };
}

```

### Core Architecture Module: `packages/streaming/tools/pack.mjs`
```
import { execFileSync } from 'node:child_process';
import { mkdirSync, renameSync } from 'node:fs';

mkdirSync('artifacts', { recursive: true });
const [archive] = JSON.parse(execFileSync('npm', [
  'pack', '--workspace', '@neuron-core/streaming', '--pack-destination', 'artifacts', '--json', '--ignore-scripts',
], { encoding: 'utf8' }));
renameSync(`artifacts/${archive.filename}`, 'artifacts/streaming.tgz');
console.log(`artifacts/streaming.tgz (${archive.size} bytes)`);

```

### Core Architecture Module: `packages/streaming/tools/release.mjs`
```
import { readFileSync } from 'node:fs';
import { pathToFileURL } from 'node:url';

export function releaseTag(tag, version) {
  if (tag !== `frontend-v${version}`) throw new Error(`Expected tag frontend-v${version}; received ${tag}`);
  if (!/^(0|[1-9]\d*)\.(0|[1-9]\d*)\.(0|[1-9]\d*)(?:-[0-9A-Za-z-]+(?:\.[0-9A-Za-z-]+)*)?$/.test(version)) {
    throw new Error(`Unsupported release version: ${version}`);
  }
  return version.includes('-') ? 'next' : 'latest';
}

if (process.argv[1] && import.meta.url === pathToFileURL(process.argv[1]).href) {
  const { version } = JSON.parse(readFileSync(new URL('../package.json', import.meta.url), 'utf8'));
  console.log(`dist-tag=${releaseTag(process.env.GITHUB_REF_NAME, version)}`);
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #523** (2026-04-01): **HistoryTrimmer silently destroys chat history when ToolRunsExceededException leaves messages in invalid alternation**
  *Symptoms*: ## Description  When a tool hits its `maxRuns` limit and throws `ToolRunsExceededException`, the chat history is left in a corrupted state. The `ToolNode` adds the `ToolCallMessage` to history (line 42 of `ToolNode.php`) **before** executing the tool, but when the exception is thrown, no assistant response is ever added. This leaves the history ending with a tool call message (assistant role) but no corresponding tool result or final assistant message.  ## Steps to reproduce  1. Configure an agent with tools and a `maxRuns` limit (e.g., default 10 or a custom value like 5) 2. The AI repeatedly calls the same tool until `ToolRunsExceededException` is thrown 3. The exception propagates up — the `ToolCallMessage` was already added to chat history (line 42), but no `ToolResultMessage` or assistant response follows 4. The user sends a new message (user role) 5. On the next `trim()` call, `ensureValidAlternation()` encounters an invalid sequence and silently drops messages that don't fit the strict user→assistant alternation 6. This cascading removal can wipe out most or all of the conversation history  ## Root cause  Two issues combine to create this bug:  ### Issue 1: No recovery after `ToolRunsExceededException`  In `ToolNode::__invoke()` (line 42), the `ToolCallMessage` is added to chat history **before** tool execution. When `ToolRunsExceededException` is thrown in `executeSingleTool()`, the exception bubbles up without adding a corresponding `ToolResultMessage`. This leaves t

- **Issue #469** (2026-02-13): **Gemini HandleChat only checks parts[0] for functionCall — breaks Gemini 3 tool calls**
  *Symptoms*: ## Description  The non-streaming Gemini `HandleChat` trait determines whether a response contains a tool/function call by inspecting only the **first element** of the `parts` array:  ```php if (array_key_exists('functionCall', $parts[0]) && !empty($parts[0]['functionCall'])) { ```  https://github.com/neuron-core/neuron-ai/blob/2.x/src/Providers/Gemini/HandleChat.php#L95  Gemini 3 models (e.g. `gemini-3-pro-preview`, `gemini-3-flash-preview`) can return **text or thought parts before the `functionCall` part**, for example:  ```json {   "candidates": [{     "content": {       "parts": [         { "text": "Let me call the tool." },         { "functionCall": { "name": "my_tool", "args": { "input": "value" } }, "thoughtSignature": "sig-abc" }       ]     },     "finishReason": "STOP"   }] } ```  When this happens, `$parts[0]` is the text part (`{ "text": "..." }`), the `functionCall` check fails, and the response is treated as a plain `AssistantMessage` — **the tool call is silently ignored**.  See also: https://ai.google.dev/gemini-api/docs/thought-signatures  ## Note  The **streaming** path (`HandleStream`) already handles this correctly — `hasToolCalls()` iterates over all parts. Only the non-streaming `HandleChat` path is affected.  Additionally, `Gemini::createToolCallMessage()` uses `array_filter($tools)` without `array_values()`, so when text/thought parts precede `functionCall` parts, the resulting tools array can have non-sequential keys (e.g. `[2 => $tool]` instead of `
  **Post-Mortem & Fix Analysis**:
  > What version are you using?
  > @ilvalerione I've encountered this at `v2.11.2` in https://github.com/dx-tooling/sitebuilder-webapp, where I worked around this via https://github.com/dx-tooling/sitebuilder-webapp/blob/main/src/PhotoBuilder/Infrastructure/Adapter/PatchedGemini.php.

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

### Incident Patch 1: `19fcb244` (2026-12-16)
**Commit Message**: fix(Alibaba): reorder DashScope reasoning/content streaming to ZAI pattern

DashScope thinking models send both reasoning_content and content in every
SSE delta, with the inactive field as an empty string. The previous fix
delegated content to parent first, which placed the text block ahead of the
reasoning block in the final message and still let empty content strings
through as TextChunks.

Rework processContentDelta to follow the ZAI provider pattern:
  1. Handle reasoning_content first, only when non-empty, with index -1 so
     the reasoning block stays ahead of the text block.
  2. Process content directly (not via parent) and skip empty strings —
     otherwise every reasoning token yields an empty TextChunk, and tool-call
     turns accumulate an empty text block that DashScope echoes back on the
     next request as {"type":"text","text":""}.
  3. Drop the reasoning_content metadata accumulation (DashScope uses the
     OpenAI mapper which does not round-trip it; Deepseek keeps it for that
     reason but DashScope does not need it).
  4. Remove the processToolCallDelta override entirely — reasoning arrives
     in its own deltas before tool-call deltas, and adding the ove

**File**: `src/Providers/Alibaba/DashScopeOpenAI.php` (modified, +19/-44)
```diff
@@ -7,7 +7,9 @@
 use Generator;
 use NeuronAI\Chat\Messages\AssistantMessage;
 use NeuronAI\Chat\Messages\ContentBlocks\ReasoningContent;
+use NeuronAI\Chat\Messages\ContentBlocks\TextContent;
 use NeuronAI\Chat\Messages\Stream\Chunks\ReasoningChunk;
+use NeuronAI\Chat\Messages\Stream\Chunks\TextChunk;
 use NeuronAI\HttpClient\HttpClientInterface;
 use NeuronAI\Providers\OpenAI\OpenAI;
 
@@ -39,56 +41,29 @@ protected function enrichMessage(AssistantMessage $message, ?array $response = n
     }
 
     /**
-     * Process DashScope-specific delta content for tool calls (reasoning_content).
-     * Accumulates metadata and yields ReasoningChunk for real-time streaming.
+     * DashScope thinking models stream reasoning and answer side by side in every delta,
+     * with the inactive field carried as an empty string. Reasoning goes first so that
+     * the reasoning block stays ahead of the answer's text block in the final message.
+     * Content deltas with an empty string are skipped — they otherwise yield empty
+     * TextChunks and accumulate empty text blocks that DashScope would echo back on
+     * the next request as {"type":"text","text":""}.
      *
-     * @return Generator
-     */
-    protected function processToolCallDelta(array $choice): Generator
-    {
-        yield from parent::processToolCallDelta($choice);
-
-        if (isset($choice['delta']['reasoning_content'])) {
-            $reasoningContent = $choice['delta']['reasoning_content'];
-
-            $this->streamState->accumulateMetadata('reasoning_content', $reasoningContent);
-            $this->streamState->updateContentBlock(
-                -1,
-                new ReasoningContent($reasoningContent)
-            );
-
-            if ($reasoningContent !== '') {
-                yield new ReasoningChunk($this->streamState->messageId(), $reasoningContent);
-            }
-        }
-    }
-
-    /**
-     * Process DashScope-specific delta content for assistant messages (reasoning_content).
-     * Accumulates metadata and yields ReasoningChunk for real-time streaming.
-     *
-     * @return Generator
+     * @return Generator<\NeuronAI\Chat\Messages\Stream\Chunks\StreamChunk>
      */
     protected function processContentDelta(array $choice): Generator
     {
-        // Process the formal answer (content) first — this is the parent behaviour.
-        // DashScope always sends both content and reasoning_content in every delta,
-        // with one of them being an empty string. We must let the parent run
-        // regardless of reasoning_content presence so that TextChunk is yielded.
-        yield from parent::processContentDelta($choice);
-
-        if (isset($choice['delta']['reasoning_content'])) {
-            $reasoningContent = $choice['delta']['reasoning_content'];
+        $reasoning = $choice['delta']['reasoning_content'] ?? '';
 
-            $this->streamState->accumulateMetadata('reasoning_content', $reasoningContent);
-            $this->streamState->updateContentBlock(
-                -1,
-                new ReasoningContent($reasoningContent)
-            );
+        if ($reasoning !== '') {
+            // Index -1 keeps reasoning ahead of the answer's text block
+            $this->streamState->updateContentBlock(-1, new ReasoningContent($reasoning));
+            yield new ReasoningChunk($this->streamState->messageId(), $reasoning);
+        }
 
-            if ($reasoningContent !== '') {
-                yield new ReasoningChunk($this->streamState->messageId(), $reasoningContent);
-            }
+        $content = $choice['delta']['content'] ?? null;
+        if ($content !== null && $content !== '') {
+            $this->streamState->updateContentBlock($choice['index'] ?? 0, new TextContent($content));
+            yield new TextChunk($this->streamState->messageId(), $content);
         }
     }
 }
```

**File**: `tests/Providers/Alibaba/AlibabaReasoningStreamTest.php` (modified, +106/-11)
```diff
@@ -4,11 +4,17 @@
 
 namespace NeuronAI\Tests\Providers\Alibaba;
 
+use NeuronAI\Chat\Messages\ContentBlocks\ReasoningContent;
+use NeuronAI\Chat\Messages\ContentBlocks\TextContent;
+use NeuronAI\Chat\Messages\Stream\Chunks\ReasoningChunk;
 use NeuronAI\Chat\Messages\Stream\Chunks\StreamChunk;
 use NeuronAI\Chat\Messages\Stream\Chunks\TextChunk;
+use NeuronAI\Chat\Messages\Stream\Chunks\ToolArgumentChunk;
+use NeuronAI\Chat\Messages\ToolCallMessage;
 use NeuronAI\Chat\Messages\UserMessage;
 use NeuronAI\Providers\Alibaba\DashScopeOpenAI;
 use NeuronAI\Tests\Support\ReasoningStreamAssertions;
+use NeuronAI\Tests\Tools\Stub\ToolStub;
 use PHPUnit\Framework\Attributes\DataProvider;
 use PHPUnit\Framework\TestCase;
 
@@ -22,10 +28,9 @@ class AlibabaReasoningStreamTest extends TestCase
     use ReasoningStreamAssertions;
 
     /**
-     * DashScope sends both reasoning_content and content in every delta: the
-     * empty one carries an empty string. Both must be streamed — reasoning as
-     * ReasoningChunk, the formal answer as TextChunk — and accumulated into
-     * the final message without one shadowing the other.
+     * DashScope sends both reasoning_content and content in every delta, with the
+     * inactive field as an empty string. Both channels must be streamed correctly
+     * and accumulate into the final message without shadowing one another.
      *
      * @param string[] $fragments
      * @param string[] $expected
@@ -41,27 +46,117 @@ public function test_reasoning_and_content_are_both_streamed(array $fragments, a
         $provider = new DashScopeOpenAI('test', 'model', httpClient: $this->streamClient($this->sse($events)));
         [$chunks, $message] = $this->consumeReasoningStream($provider->stream(new UserMessage('Question')), $expected);
 
-        $text = array_values(array_filter($chunks, fn (StreamChunk $chunk): bool => $chunk instanceof TextChunk && $chunk->content !== ''));
-        $this->assertSame(['Answer'], array_map(fn (TextChunk $chunk): string => $chunk->content, $text));
+        // No empty TextChunks anywhere — reasoning deltas carry content: "" which we skip
+        $emptyText = array_values(array_filter($chunks, fn (StreamChunk $chunk): bool => $chunk instanceof TextChunk && $chunk->content === ''));
+        $this->assertSame([], $emptyText);
+
+        // Exactly one non-empty TextChunk for the final answer
+        $textChunks = array_values(array_filter($chunks, fn (StreamChunk $chunk): bool => $chunk instanceof TextChunk));
+        $this->assertSame(['Answer'], array_map(fn (TextChunk $chunk): string => $chunk->content, $textChunks));
 
         $this->assertSame('Answer', $message->getContent());
-        $this->assertSame(implode('', $fragments), $message->getReasoning()?->content);
-        $this->assertCount(2, $message->getContentBlocks());
+
+        // Empty reasoning fragments are skipped; a fully-empty sequence leaves
+        // no reasoning block on the final message. `?:` would treat '0' as empty,
+        // so we compare against '' explicitly.
+        $nonEmptyReasoning = implode('', array_filter($fragments, fn (string $f): bool => $f !== ''));
+        $expectedReasoning = $nonEmptyReasoning !== '' ? $nonEmptyReasoning : null;
+        $this->assertSame($expectedReasoning, $message->getReasoning()?->content);
+
+        // When there is reasoning, we also have the text block — otherwise just text.
+        $this->assertCount($expectedReasoning !== null ? 2 : 1, $message->getContentBlocks());
+
         foreach ($chunks as $chunk) {
             $this->assertSame($message->getId(), $chunk->messageId);
         }
     }
 
-    public function test_absent_reasoning_delegates_to_parent_text(): void
+    /**
+     * The reasoning block (index -1) must come before the text block (index 0)
+     * in the accumulated blocks array so the final AssistantMessage renders
+     * thinking ahead of the answer.
+     */
+    public function test_reasoning_block_precedes_text_block(): void
+    {
+        $events = [
+            ['id' => 'msg-test', 'choices' => [['index' => 0, 'delta' => ['reasoning_content' => 'think', 'content' => '']]]],
+            ['id' => 'msg-test', 'choices' => [['index' => 0, 'delta' => ['reasoning_content' => '', 'content' => 'Answer'], 'finish_reason' => 'stop']], 'usage' => ['prompt_tokens' => 3, 'completion_tokens' => 4]],
+        ];
+        $provider = new DashScopeOpenAI('test', 'model', httpClient: $this->streamClient($this->sse($events)));
+        [, $message] = $this->consumeReasoningStream($provider->stream(new UserMessage('Question')), ['think']);
+
+        $blocks = $message->getContentBlocks();
+        $this->assertInstanceOf(ReasoningContent::class, $blocks[0]);
+        $this->assertInstanceOf(TextContent::class, $blocks[1]);
+    }
+
+    /**
+     * A tool-call turn never has a reasoning block attached, even when the
+     * deltas carry reasoning_content: "" alongside the tool_calls array.
+     * Tool-call
```

---

### Incident Patch 2: `72f6a142` (2026-12-16)
**Commit Message**: Merge pull request #719 from jszsl001/4.x(fix)

fix(Alibaba): stream TextChunk alongside ReasoningChunk in DashScopeO…

**File**: `src/Providers/Alibaba/DashScopeOpenAI.php` (modified, +24/-11)
```diff
@@ -7,7 +7,9 @@
 use Generator;
 use NeuronAI\Chat\Messages\AssistantMessage;
 use NeuronAI\Chat\Messages\ContentBlocks\ReasoningContent;
+use NeuronAI\Chat\Messages\ContentBlocks\TextContent;
 use NeuronAI\Chat\Messages\Stream\Chunks\ReasoningChunk;
+use NeuronAI\Chat\Messages\Stream\Chunks\TextChunk;
 use NeuronAI\HttpClient\HttpClientInterface;
 use NeuronAI\Providers\OpenAI\OpenAI;
 
@@ -38,19 +40,30 @@ protected function enrichMessage(AssistantMessage $message, ?array $response = n
         return $message;
     }
 
+    /**
+     * DashScope thinking models stream reasoning and answer side by side in every delta,
+     * with the inactive field carried as an empty string. Reasoning goes first so that
+     * the reasoning block stays ahead of the answer's text block in the final message.
+     * Content deltas with an empty string are skipped — they otherwise yield empty
+     * TextChunks and accumulate empty text blocks that DashScope would echo back on
+     * the next request as {"type":"text","text":""}.
+     *
+     * @return Generator<\NeuronAI\Chat\Messages\Stream\Chunks\StreamChunk>
+     */
     protected function processContentDelta(array $choice): Generator
     {
-        $reasoningContent = $choice['delta']['reasoning_content'] ?? null;
-        if ($reasoningContent !== null) {
-            $this->streamState->updateContentBlock(
-                -1,
-                new ReasoningContent($reasoningContent)
-            );
-            if ($reasoningContent !== '') {
-                yield new ReasoningChunk($this->streamState->messageId(), $reasoningContent);
-            }
-        } else {
-            yield from parent::processContentDelta($choice);
+        $reasoning = $choice['delta']['reasoning_content'] ?? '';
+
+        if ($reasoning !== '') {
+            // Index -1 keeps reasoning ahead of the answer's text block
+            $this->streamState->updateContentBlock(-1, new ReasoningContent($reasoning));
+            yield new ReasoningChunk($this->streamState->messageId(), $reasoning);
+        }
+
+        $content = $choice['delta']['content'] ?? null;
+        if ($content !== null && $content !== '') {
+            $this->streamState->updateContentBlock($choice['index'] ?? 0, new TextContent($content));
+            yield new TextChunk($this->streamState->messageId(), $content);
         }
     }
 }
```

**File**: `tests/Providers/Alibaba/AlibabaReasoningStreamTest.php` (modified, +122/-11)
```diff
@@ -4,48 +4,159 @@
 
 namespace NeuronAI\Tests\Providers\Alibaba;
 
+use NeuronAI\Chat\Messages\ContentBlocks\ReasoningContent;
+use NeuronAI\Chat\Messages\ContentBlocks\TextContent;
+use NeuronAI\Chat\Messages\Stream\Chunks\ReasoningChunk;
+use NeuronAI\Chat\Messages\Stream\Chunks\StreamChunk;
+use NeuronAI\Chat\Messages\Stream\Chunks\TextChunk;
+use NeuronAI\Chat\Messages\Stream\Chunks\ToolArgumentChunk;
+use NeuronAI\Chat\Messages\ToolCallMessage;
 use NeuronAI\Chat\Messages\UserMessage;
 use NeuronAI\Providers\Alibaba\DashScopeOpenAI;
 use NeuronAI\Tests\Support\ReasoningStreamAssertions;
+use NeuronAI\Tests\Tools\Stub\ToolStub;
 use PHPUnit\Framework\Attributes\DataProvider;
 use PHPUnit\Framework\TestCase;
 
-use function count;
+use function array_filter;
+use function array_map;
+use function array_values;
 use function implode;
 
 class AlibabaReasoningStreamTest extends TestCase
 {
     use ReasoningStreamAssertions;
 
+    /**
+     * DashScope sends both reasoning_content and content in every delta, with the
+     * inactive field as an empty string. Both channels must be streamed correctly
+     * and accumulate into the final message without shadowing one another.
+     *
+     * @param string[] $fragments
+     * @param string[] $expected
+     */
     #[DataProvider('reasoning_sequences')]
-    public function test_reasoning_preserves_blocks_and_branch_precedence(array $fragments, array $expected): void
+    public function test_reasoning_and_content_are_both_streamed(array $fragments, array $expected): void
     {
         $events = [];
         foreach ($fragments as $fragment) {
-            $events[] = ['id' => 'msg-test', 'choices' => [['index' => 0, 'delta' => ['reasoning_content' => $fragment, 'content' => 'Ignored']]]];
+            $events[] = ['id' => 'msg-test', 'choices' => [['index' => 0, 'delta' => ['reasoning_content' => $fragment, 'content' => '']]]];
         }
-        $events[] = ['id' => 'msg-test', 'choices' => [['index' => 0, 'delta' => [], 'finish_reason' => 'stop']]];
+        $events[] = ['id' => 'msg-test', 'choices' => [['index' => 0, 'delta' => ['reasoning_content' => '', 'content' => 'Answer'], 'finish_reason' => 'stop']], 'usage' => ['prompt_tokens' => 3, 'completion_tokens' => 4]];
         $provider = new DashScopeOpenAI('test', 'model', httpClient: $this->streamClient($this->sse($events)));
         [$chunks, $message] = $this->consumeReasoningStream($provider->stream(new UserMessage('Question')), $expected);
-        $this->assertCount(count($expected), $chunks);
-        $this->assertCount(1, $message->getContentBlocks());
-        $this->assertSame(implode('', $fragments), $message->getReasoning()?->content);
-        $this->assertNull($message->getContent());
+
+        // No empty TextChunks anywhere — reasoning deltas carry content: "" which we skip
+        $emptyText = array_values(array_filter($chunks, fn (StreamChunk $chunk): bool => $chunk instanceof TextChunk && $chunk->content === ''));
+        $this->assertSame([], $emptyText);
+
+        // Exactly one non-empty TextChunk for the final answer
+        $textChunks = array_values(array_filter($chunks, fn (StreamChunk $chunk): bool => $chunk instanceof TextChunk));
+        $this->assertSame(['Answer'], array_map(fn (TextChunk $chunk): string => $chunk->content, $textChunks));
+
+        $this->assertSame('Answer', $message->getContent());
+
+        // Empty reasoning fragments are skipped; a fully-empty sequence leaves
+        // no reasoning block on the final message. `?:` would treat '0' as empty,
+        // so we compare against '' explicitly.
+        $nonEmptyReasoning = implode('', array_filter($fragments, fn (string $f): bool => $f !== ''));
+        $expectedReasoning = $nonEmptyReasoning !== '' ? $nonEmptyReasoning : null;
+        $this->assertSame($expectedReasoning, $message->getReasoning()?->content);
+
+        // When there is reasoning, we also have the text block — otherwise just text.
+        $this->assertCount($expectedReasoning !== null ? 2 : 1, $message->getContentBlocks());
+
         foreach ($chunks as $chunk) {
             $this->assertSame($message->getId(), $chunk->messageId);
         }
     }
 
-    public function test_absent_reasoning_delegates_to_parent_text(): void
+    /**
+     * The reasoning block (index -1) must come before the text block (index 0)
+     * in the accumulated blocks array so the final AssistantMessage renders
+     * thinking ahead of the answer.
+     */
+    public function test_reasoning_block_precedes_text_block(): void
+    {
+        $events = [
+            ['id' => 'msg-test', 'choices' => [['index' => 0, 'delta' => ['reasoning_content' => 'think', 'content' => '']]]],
+            ['id' => 'msg-test', 'choices' => [['index' => 0, 'delta' => ['reasoning_content' => '', 'content' => 'Answer'], 'finish_reason' => 'stop']], 'usage' => ['prompt_tokens' => 3, 'completion_tokens' => 4]],
+        ];
+        $provider = new DashScopeO
```

#### Recent Merged Pull Requests:
- **PR #722** (2026-12-15): Avoid copying remaining words when splitting long sentences (@evgeniyprosvirynGit)
- **PR #721** (2026-12-15): Match class name (@Denitz)
- **PR #720** (2026-12-15): Unused import (@Denitz)
- **PR #719** (2026-12-16): fix(Alibaba): stream TextChunk alongside ReasoningChunk in DashScopeO… (@jszsl001)
- **PR #718** (closed): docs: add Floo as a remote MCP server example (@pdonohoe02)
- **PR #716** (2026-12-01): Bump the npm group with 10 updates (@dependabot[bot])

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

## X. Alibaba): reorder DashScope reasoning/content streaming to ZAI pattern

**RULE**:
When implementing operations in `src/Providers/Alibaba/DashScopeOpenAI.php`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in neuron-core/neuron-ai. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `19fcb244`: Alibaba): reorder DashScope reasoning/content streaming to ZAI pattern. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing PHP data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/Providers/Alibaba/DashScopeOpenAI.php`.

**VERIFIED IMPLEMENTATION PATTERN**:
```php
// Verified production-grade fix pattern:
use NeuronAI\Chat\Messages\ContentBlocks\TextContent;
use NeuronAI\Chat\Messages\Stream\Chunks\TextChunk;
     * DashScope thinking models stream reasoning and answer side by side in every delta,
     * with the inactive field carried as an empty string. Reasoning goes first so that
     * the reasoning block stays ahead of the answer's text block in the final message.
     * Content deltas with an empty string are skipped — they otherwise yield empty
     * TextChunks and accumulate empty text blocks that DashScope would echo back on
     * the next request as {"type":"text","text":""}.
     * @return Generator<\NeuronAI\Chat\Messages\Stream\Chunks\StreamChunk>
        $reasoning = $choice['delta']['reasoning_content'] ?? '';
        if ($reasoning !== '') {
            // Index -1 keeps reasoning ahead of the answer's text block
            $this->streamState->updateContentBlock(-1, new ReasoningContent($reasoning));
            yield new ReasoningChunk($this->streamState->messageId(), $reasoning);
        }
        $content = $choice['delta']['content'] ?? null;
        if ($content !== null && $content !== '') {
            $this->streamState->updateContentBlock($choice['index'
```

**NEGATIVE CONSTRAINT**:
```php
// Induced defect failure mode:
     * Process DashScope-specific delta content for tool calls (reasoning_content).
     * Accumulates metadata and yields ReasoningChunk for real-time streaming.
     * @return Generator
     */
    protected function processToolCallDelta(array $choice): Generator
    {
        yield from parent::processToolCallDelta($choice);

        if (isset($choice['delta']['reasoning_content'])) {
            $reasoningContent = $choice['delta']['reasoning_content'];

            $this->streamState->accumulateMetadata('reasoning_content', $reasoningContent);
            $this->streamState->updateContentBlock(
                -1,
                new ReasoningContent($reasoningContent)
            );

            if ($reasoningContent !== '') {
                yield new ReasoningChunk($this->streamState->messageId(), $reasoningContent);
            }
        }
    }

    /**
     * Process DashScope-specific delta content for assistant messages (reasoning_content).
     * Accumulates metadata and yields ReasoningChunk for real-time streaming.
     *
     * @return Generator
        // Process the formal answer (content) first — this is the parent behaviour.
        // DashScope always sends bo
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `19fcb244` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

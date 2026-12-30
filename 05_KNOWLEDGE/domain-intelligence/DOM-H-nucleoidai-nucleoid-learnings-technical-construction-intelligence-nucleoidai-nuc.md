# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: nucleoidai-nucleoid-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "nucleoidai-nucleoid-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-30T02:00:22.791Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-nucleoidai-nucleoid-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [nucleoidai-nucleoid-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-30T02:00:22.791Z`  
> **Learning ID**: `LEARN-EVO-nucleoidai-nucleoid-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), D (Research & Knowledge Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), F (Design Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 59%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from nucleoidai-nucleoid-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/nucleoidai-nucleoid-learnings.md`  
> **Source**: github ([https://github.com/NucleoidAI/Nucleoid](https://github.com/NucleoidAI/Nucleoid))  
> **Source Version**: `709b55b4`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-30T02:00:12.632Z  
> **Learning ID**: `learn-github-nucleoidai-nucleoid`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): NucleoidAI/Nucleoid

> **Canonical Artifact**: `07_PROJECT_LEARNING/nucleoidai-nucleoid-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/NucleoidAI/Nucleoid](https://github.com/NucleoidAI/Nucleoid))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-30T02:00:12.627Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `NucleoidAI/Nucleoid`
- **Description**: Logic Language 🌱🐋🌍
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 777 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: Cargo.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `arc/agentic/src/conductor/opencode-worker.ts`
```
import { mkdirSync } from "node:fs";
import { registerHooks } from "node:module";
import { join } from "node:path";
import { readReasoning } from "./agent.ts";
import {
  describe,
  EventReader,
  PROGRESS_EVENTS,
  REASONING_EVENTS,
} from "./opencode-events.ts";
import { report, serve, settings } from "./worker.ts";

registerHooks({
  resolve(specifier, context, next) {
    if (specifier === "@ff-labs/fff-node") {
      throw new Error("The agent has no files to search");
    }
    return next(specifier, context);
  },
});
const { Model, OpenCode } = await import("@opencode/sdk");

/** The session's title; with a title given, OpenCode asks no model for one. */
const title = "arc3";

/** The name `opencode.jsonc` gives the workbench, which its tools start with. */
const workbench = "arc";

/** How many seconds OpenCode may take to reach the workbench. */
const connectLimit = 30;

const { config, directory, home, agent, model, reasoning } = settings;
const { id, providerID, variant } = Model.Ref.parse(model);
const location = { directory };
const data: string = join(home, "data", "opencode");
mkdirSync(data, { recursive: true });

const opencode = await OpenCode.create({
  // Only the agent's directory and the run's settings configure OpenCode:
  // neither the working directory nor Claude Code's files do.
  config: {
    directory: config,
    project: false,
    claude: false,
    ...(reasoning ? { content: JSON.stringify(reasoningModel()) } : {}),
  },
  instructions: { claude: false },
  database: { path: join(data, "opencode.db") },
  // The configuration names the model, and the agent has no files to watch.
  models: { fetch: false },
  fs: { filewatcher: false },
  fetch: inOrder(process.env.ARC_WORKBENCH_URL),
});

if (reasoning && !(await declaresModel())) {
  throw new Error(`it does not know the model ${model}`);
}
const { id: sessionID } = await opencode.sessions.create({
  title,
  agent,
  model: { id, providerID, ...(variant === undefined ? {} : { variant }) },
  location,
});
report({ type: "session", session: sessionID });

const reader = new EventReader();
let connected = false;

serve({
  converse: async (text: string) => {
    if (!connected) {
      await connect();
      connected = true;
    }
    await converse(text);
  },
  interrupt: async () => {
    await opencode.sessions.interrupt({ sessionID });
  },
  close: () => opencode.close(),
});

function reasoningModel(): object {
  const body = readReasoning(config);
  return { providers: { [providerID]: { models: { [id]: { body } } } } };
}

async function declaresModel(): Promise<boolean> {
  const sources = await opencode.config.get({ location });
  return sources.some(
    (source) =>
      source.type === "document" &&
      source.path !== undefined &&
      source.info.providers?.[providerID]?.models?.[id] !== undefined,
  );
}

/**
 * Waits until OpenCode has the workbench's tools. Left to itself it waits two
 * seconds and then asks the model without them.
 */
async function connect(): Promise<void> {
  const changes = opencode.events.subscribe({
    types: ["mcp.status.changed"],
    signal: AbortSignal.timeout(connectLimit * 1000),
  });

  // The first event only tells that the subscription stands.
  for await (const _change of changes) {
    const { data: servers } = await opencode.mcp.list({ location });
    const status = servers.find(({ name }) => name === workbench)?.status;
    switch (status?.status) {
      case "connected":
        return;
      case "failed":
      case "needs_auth":
        throw new Error(`it cannot reach the workbench: ${status.error}`);
      case "disabled":
        throw new Error("its configuration disables the workbench");
    }
  }
  throw new Error(
    `it did not reach the workbench, the server "${workbench}" of its configuration, within ${connectLimit} seconds`,
  );
}

/** Gives the agent one message and follows it until it stops. */
async function converse(text: string): Promise<void> {
  const events = opencode.events.subscribe({
    types: [
      ...PROGRESS_EVENTS,
      ...(reasoning ? REASONING_EVENTS : []),
      "permission.asked",
      "session.execution.succeeded",
      "session.execution.failed",
      "session.execution.interrupted",
    ],
  });

  for await (const event of events) {
    if (event.type === "server.connected") {
      // The subscription stands, so no event of the answer is missed.
      await opencode.sessions.prompt({ sessionID, text });
      continue;
    }
    if (event.data.sessionID !== sessionID) {
      continue;
    }
    switch (event.type) {
      case "session.execution.succeeded":
        return;
      case "session.execution.failed":
        throw new Error(describe(event.data.error));
      case "session.execution.interrupted":
        throw new Error(
          `the conversation was interrupted: ${event.data.reason}`,
        );
      case "permission.asked":
        // A call that the agent's permissions leave to a person would wait for
        // an answer that nobody gives.
        await opencode.permission.reply({
          sessionID,
          requestID: event.data.id,
          decision: "reject",
          message: "permission_not_granted",
        });
        break;
      default:
        reader.read(event).forEach(report);
    }
  }
  throw new Error("it ended the conversation's events early");
}

/**
 * A `fetch` that sends the requests to one address one after another. Node
 * opens a connection for each request under way, so the calls the model makes
 * together would otherwise reach the workbench in any order.
 */
function inOrder(address: string | undefined): typeof fetch {
  let last: Promise<unknown> = Promise.resolve();

  return (input, init) => {
    const url: string = input instanceof Request ? input.url : String(input);
    if (url !== address) {
      return fetch(input, init);
    }
    const response: Promise<Response> = last.then(() => fetch(input, init));
    last = response.catch(() => undefined);
    return response;
  };
}

```

### Core Architecture Module: `arc/agentic/src/conductor/pi-worker.ts`
```
import { join } from "node:path";
import {
  createAgentSession,
  createExtensionRuntime,
  defineTool,
  ModelRuntime,
  SessionManager,
  SettingsManager,
  type ResourceLoader,
} from "@earendil-works/pi-coding-agent";
import { CallToolResultSchema } from "@modelcontextprotocol/sdk/types.js";
import {
  composePrompt,
  parseModel,
  readAgent,
  readReasoning,
} from "./agent.ts";
import { EventReader } from "./pi-events.ts";
import { callLimit, connect } from "./workbench.ts";
import { report, serve, settings } from "./worker.ts";

const toolPrefix = "arc_";

const retries = 6;

const { config, directory, home, agent, model, reasoning } = settings;
const { steps, instructions } = readAgent(config, agent);

const modelRuntime = await ModelRuntime.create({
  authPath: join(home, "auth.json"),
  modelsPath: join(config, "pi.json"),
  modelsStorePath: join(home, "models-store.json"),
});
const invalid: string | undefined = modelRuntime.getError();
if (invalid !== undefined) {
  throw new Error(invalid);
}
const { provider, id } = parseModel(model);
const known = modelRuntime.getModel(provider, id);
if (!known) {
  throw new Error(`it does not know the model ${model}`);
}
const prompt: string = composePrompt(
  instructions,
  { provider, id, name: known.name },
  directory,
);

const { client, tools } = await connect();

const resourceLoader: ResourceLoader = {
  getExtensions: () => ({
    extensions: [],
    errors: [],
    runtime: createExtensionRuntime(),
  }),
  getSkills: () => ({ skills: [], diagnostics: [] }),
  getPrompts: () => ({ prompts: [], diagnostics: [] }),
  getThemes: () => ({ themes: [], diagnostics: [] }),
  getAgentsFiles: () => ({ agentsFiles: [] }),
  getSystemPrompt: () => prompt,
  getSystemPromptSource: () => undefined,
  getAppendSystemPrompt: () => [],
  getAppendSystemPromptSources: () => [],
  extendResources: () => undefined,
  reload: () => Promise.resolve(),
};

const { session } = await createAgentSession({
  cwd: directory,
  agentDir: home,
  modelRuntime,
  model: reasoning
    ? {
        ...known,
        samplingParams: {
          ...known.samplingParams,
          ...readReasoning(config),
        },
      }
    : known,
  thinkingLevel: "off",
  resourceLoader,
  sessionManager: SessionManager.create(directory, join(home, "sessions")),
  settingsManager: SettingsManager.inMemory({
    cacheWarming: "off",
    retry: { maxRetries: retries },
  }),
  noTools: "builtin",
  customTools: tools.map(({ name, description = "", inputSchema }) =>
    defineTool({
      name: `${toolPrefix}${name}`,
      label: name,
      description,
      parameters: inputSchema,
      executionMode: "sequential",
      execute: async (_call, input, signal) => {
        const { content } = CallToolResultSchema.parse(
          await client.callTool(
            { name, arguments: input as Record<string, unknown> },
            undefined,
            { timeout: callLimit, ...(signal ? { signal } : {}) },
          ),
        );
        return {
          content: content.flatMap((part) =>
            part.type === "text" ? [{ type: "text", text: part.text }] : [],
          ),
          details: undefined,
        };
      },
    }),
  ),
});
report({ type: "session", session: session.sessionId });

const reader = new EventReader();
let requests = 0;
let interrupted = false;
session.subscribe((event) => {
  if (event.type === "message_update" && !reasoning) {
    return;
  }
  reader
    .read(event)
    .filter(({ type }) => !interrupted || type !== "tool_failed")
    .forEach(report);
  if (
    event.type === "turn_end" &&
    event.message.role === "assistant" &&
    event.message.stopReason !== "error"
  ) {
    requests += 1;
    if (requests === steps) {
      void interrupt();
    }
  }
});

serve({
  converse: async (text: string) => {
    requests = 0;
    interrupted = false;
    await session.prompt(text, { expandPromptTemplates: false });
    const answer = session.messages.findLast(
      (message) => message.role === "assistant",
    );
    if (answer?.stopReason === "error") {
      throw new Error(answer.errorMessage ?? "the model request failed");
    }
  },
  interrupt,
  close: async () => {
    session.dispose();
    await client.close();
  },
});

async function interrupt(): Promise<void> {
  interrupted = true;
  await session.abort();
}

```

### Core Architecture Module: `arc/agentic/src/conductor/qwen-code-worker.ts`
```
import { mkdirSync, readFileSync, writeFileSync } from "node:fs";
import { tmpdir } from "node:os";
import { join } from "node:path";
import { PassThrough } from "node:stream";
import {
  query,
  type SDKResultMessage,
  type SDKSystemMessage,
  type SDKUserMessage,
} from "@qwen-code/sdk";
import * as z from "zod";
import { messageOf } from "../core/errors.ts";
import { parse } from "../core/validation.ts";
import {
  composePrompt,
  parseModel,
  readAgent,
  readReasoning,
} from "./agent.ts";
import { EventReader } from "./qwen-code-events.ts";
import { callLimit, connect } from "./workbench.ts";
import { report, serve, settings } from "./worker.ts";

const workbench = "arc";

const toolPrefix = `mcp__${workbench}__`;

const Configuration = z.looseObject({
  modelProviders: z.record(
    z.string(),
    z.array(
      z.looseObject({
        id: z.string(),
        name: z.string().optional(),
        generationConfig: z
          .looseObject({ extra_body: z.looseObject({}).prefault({}) })
          .prefault({}),
      }),
    ),
  ),
  modelPricing: z
    .record(
      z.string(),
      z.looseObject({
        inputPerMillionTokens: z.number(),
        cachedInputPerMillionTokens: z.number().optional(),
        outputPerMillionTokens: z.number(),
      }),
    )
    .default({}),
});

const { config, directory, agent, model, reasoning } = settings;
const { steps, instructions } = readAgent(config, agent);

const file: string = join(config, "qwen-code.json");
const configuration = parse(
  Configuration,
  JSON.parse(readFileSync(file, "utf8")),
  file,
);
const { provider, id } = parseModel(model);
const known = configuration.modelProviders[provider]?.find(
  (candidate) => candidate.id === id,
);
if (!known) {
  throw new Error(`it does not know the model ${model}`);
}

const { client, tools } = await connect();
await client.close();
known.generationConfig.extra_body.tools = tools.map(
  ({ name, description, inputSchema }) => ({
    type: "function",
    function: {
      name: `${toolPrefix}${name}`,
      description,
      parameters: inputSchema,
      strict: false,
    },
  }),
);

if (reasoning) {
  Object.assign(known.generationConfig.extra_body, readReasoning(config));
}

const project: string = join(directory, ".qwen");
const systemSettings: string = join(tmpdir(), "qwen-code.json");
mkdirSync(project, { recursive: true });
writeFileSync(join(project, ".env"), "");
writeFileSync(join(project, "output-language.md"), "");
writeFileSync(systemSettings, JSON.stringify(configuration));

const { ARC_WORKBENCH_URL = "", ARC_WORKBENCH_TOKEN = "" } = process.env;
const messages = new PassThrough({ objectMode: true });
const conversation = query({
  prompt: messages as AsyncIterable<SDKUserMessage>,
  options: {
    cwd: directory,
    env: { QWEN_CODE_SYSTEM_SETTINGS_PATH: systemSettings },
    model: id,
    permissionMode: "default",
    includePartialMessages: reasoning,
    systemPrompt: composePrompt(
      instructions.replaceAll("arc_", toolPrefix),
      { provider, id, name: known.name ?? id },
      directory,
    ),
    mcpServers: {
      [workbench]: {
        httpUrl: ARC_WORKBENCH_URL,
        headers: { Authorization: `Bearer ${ARC_WORKBENCH_TOKEN}` },
        timeout: callLimit,
        trust: true,
      },
    },
  },
});

const reader = new EventReader(steps, configuration.modelPricing[id]);
let turn: PromiseWithResolvers<void> | undefined;
let interrupted = false;
let session: string | undefined;
void follow();

serve({
  converse: async (text: string) => {
    reader.begin();
    interrupted = false;
    turn = Promise.withResolvers<void>();
    messages.write({
      type: "user",
      session_id: "",
      parent_tool_use_id: null,
      message: { role: "user", content: text },
    } satisfies SDKUserMessage);
    await turn.promise;
  },
  interrupt,
  close: () => conversation.close(),
});

async function follow(): Promise<void> {
  try {
    for await (const message of conversation) {
      reader
        .read(message)
        .filter(({ type }) => !interrupted || type !== "tool_failed")
        .forEach(report);
      if (message.type === "system" && message.subtype === "init") {
        open(message);
      } else if (message.type === "result") {
        settle(message);
      } else if (reader.exhausted && !interrupted) {
        await interrupt();
      }
    }
    turn?.reject(new Error("it ended before the agent did"));
  } catch (error) {
    turn?.reject(new Error(messageOf(error), { cause: error }));
  }
}

function open({
  session_id,
  tools: offered = [],
  mcp_servers = [],
}: SDKSystemMessage): void {
  const status: string | undefined = mcp_servers.find(
    ({ name }) => name === workbench,
  )?.status;
  const foreign: string[] = offered.filter(
    (name: string) => !name.startsWith(toolPrefix),
  );
  if (status !== "connected") {
    throw new Error(`it cannot reach the workbench: ${status ?? "unknown"}`);
  }
  if (foreign.length > 0) {
    throw new Error(`it offers tools of its own: ${foreign.join(", ")}`);
  }
  if (session !== session_id) {
    session = session_id;
    report({ type: "session", session });
  }
}

function settle(result: SDKResultMessage): void {
  if (result.is_error && !interrupted) {
    turn?.reject(new Error(result.error?.message ?? result.subtype));
  } else {
    turn?.resolve();
  }
}

async function interrupt(): Promise<void> {
  interrupted = true;
  await conversation.interrupt();
}

```

### Core Architecture Module: `arc/agentic/src/conductor/worker.ts`
```
import { parentPort, workerData } from "node:worker_threads";
import { messageOf } from "../core/errors.ts";
import type { AgentEvent } from "./conductor.ts";
import type { HostReport, HostRequest, HostSettings } from "./host.ts";

export interface Session {
  converse(text: string): Promise<void>;
  interrupt(): Promise<void>;
  close(): Promise<void>;
}

if (!parentPort) {
  throw new Error("This module runs in a worker thread");
}
const run = parentPort;
const opened = Promise.withResolvers<Session>();
let turn: Promise<void> | undefined;

export const settings = workerData as HostSettings;

run.on("message", (request: HostRequest) => {
  switch (request.type) {
    case "prompt":
      turn = answer(request.text);
      break;
    case "close":
      void close();
      break;
    case "stop":
      process.exit(1);
  }
});

export function serve(session: Session): void {
  opened.resolve(session);
}

export function report(event: AgentEvent): void {
  send({ type: "event", event });
}

async function answer(text: string): Promise<void> {
  let error: string | undefined;
  try {
    const session: Session = await opened.promise;
    await session.converse(text);
  } catch (reason) {
    error = messageOf(reason);
  }
  send({ type: "stopped", error });
}

async function close(): Promise<void> {
  const session: Session = await opened.promise;
  await session.interrupt().catch(() => undefined);
  await turn;
  await session.close();
  run.close();
}

function send(message: HostReport): void {
  run.postMessage(message);
}

```

### Core Architecture Module: `arc/agentic/src/core/decorators/index.ts`
```
export { memoize } from "./memoize.ts";
export { recover } from "./recover.ts";
export { requires } from "./requires.ts";
export {
  retry,
  Unretryable,
  unretryable,
  type RetryFailure,
  type RetryPolicy,
} from "./retry.ts";
export { serialized } from "./serialized.ts";
export { timed } from "./timed.ts";

```

### Core Architecture Module: `arc/agentic/src/core/decorators/memoize.ts`
```
import type { Method, MethodContext } from "./method.ts";

/**
 * Keeps a method's result per instance and per arguments, so a repeated call
 * returns the first call's result. Arguments are told apart by identity, as
 * `Map` keys are, and a call without arguments shares one entry. A method that
 * throws is not remembered; an async method's promise is, pending or settled.
 */
export function memoize<This extends object, Args extends unknown[], Return>(
  method: Method<This, Args, Return>,
  _context: MethodContext<This, Args, Return>,
): Method<This, Args, Return> {
  const results = new WeakMap<This, Results<Return>>();

  return function (this: This, ...args: Args): Return {
    let node: Results<Return> | undefined = results.get(this);
    if (!node) {
      node = { branches: new Map() };
      results.set(this, node);
    }
    for (const arg of args) {
      let branch: Results<Return> | undefined = node.branches.get(arg);
      if (!branch) {
        branch = { branches: new Map() };
        node.branches.set(arg, branch);
      }
      node = branch;
    }
    node.result ??= { value: method.apply(this, args) };
    return node.result.value;
  };
}

/** One node of the argument trie: a result, and the nodes of longer calls. */
interface Results<Return> {
  result?: { readonly value: Return };
  readonly branches: Map<unknown, Results<Return>>;
}

```

### Core Architecture Module: `arc/agentic/src/core/decorators/method.ts`
```
/** A method as a standard decorator receives it, with its `this` type explicit. */
export type Method<This, Args extends unknown[], Return> = (
  this: This,
  ...args: Args
) => Return;

export type AsyncMethod<This, Args extends unknown[], Return> = Method<
  This,
  Args,
  Promise<Return>
>;

/** The decorator context of a method, for decorators that replace it. */
export type MethodContext<
  This,
  Args extends unknown[],
  Return,
> = ClassMethodDecoratorContext<This, Method<This, Args, Return>>;

```

### Core Architecture Module: `arc/agentic/src/core/decorators/recover.ts`
```
import type { AsyncMethod, MethodContext } from "./method.ts";

/**
 * Turns a failure of an async method into a result: the handler receives the
 * instance, the error and the call's arguments, and what it returns is
 * returned in place of the method's own result.
 */
export function recover<This, Args extends unknown[], Return>(
  handler: (self: This, error: unknown, ...args: Args) => Return,
) {
  return function (
    method: AsyncMethod<This, Args, Return>,
    _context: MethodContext<This, Args, Promise<Return>>,
  ): AsyncMethod<This, Args, Return> {
    return async function (this: This, ...args: Args): Promise<Return> {
      try {
        return await method.apply(this, args);
      } catch (error) {
        return handler(this, error, ...args);
      }
    };
  };
}

```

### Core Architecture Module: `arc/agentic/src/core/decorators/requires.ts`
```
import type { AsyncMethod, MethodContext } from "./method.ts";

/**
 * States what must hold before an async method runs: the check receives the
 * instance and throws to refuse the call, which then never starts.
 *
 *     @requires(open)
 *     async define(input: DefineInput): Promise<Answer> { ... }
 */
export function requires<Base>(check: (self: Base) => void) {
  return function <This extends Base, Args extends unknown[], Return>(
    method: AsyncMethod<This, Args, Return>,
    _context: MethodContext<This, Args, Promise<Return>>,
  ): AsyncMethod<This, Args, Return> {
    return async function (this: This, ...args: Args): Promise<Return> {
      check(this);
      return method.apply(this, args);
    };
  };
}

```

### Core Architecture Module: `arc/agentic/src/core/decorators/retry.ts`
```
import type { AsyncMethod, MethodContext } from "./method.ts";

export interface RetryFailure {
  /** What the failed attempt threw. */
  readonly error: unknown;
  /** The failed attempt, counted from 1 within this call. */
  readonly attempt: number;
}

export interface RetryPolicy<This> {
  /**
   * How often the method may run before its error is thrown. A function is
   * read on every call, so a budget that several calls share can shrink.
   */
  readonly attempts: number | ((self: This) => number);
  /** Tells whether an error is worth another attempt. Every error is, by default. */
  readonly when?: (error: unknown) => boolean;
  /** Runs after a failed attempt that another attempt follows. */
  readonly onRetry?: (
    self: This,
    failure: RetryFailure,
  ) => void | Promise<void>;
}

/** Carries an error out of a retried method without another attempt. */
export class Unretryable extends Error {
  static {
    this.prototype.name = "Unretryable";
  }

  constructor(readonly reason: unknown) {
    super("The failure is not retried", { cause: reason });
  }
}

/**
 * Ends the surrounding retried call at once: `retry` throws the reason itself,
 * so callers never see the wrapper. Meant for `promise.catch(unretryable)`.
 */
export function unretryable(reason: unknown): never {
  throw new Unretryable(reason);
}

/**
 * Runs an async method again when it throws, up to the policy's number of
 * attempts. The last attempt's error is thrown as it is.
 */
export function retry<This>(policy: RetryPolicy<This>) {
  return function <Args extends unknown[], Return>(
    method: AsyncMethod<This, Args, Return>,
    _context: MethodContext<This, Args, Promise<Return>>,
  ): AsyncMethod<This, Args, Return> {
    return async function (this: This, ...args: Args): Promise<Return> {
      const attempts: number =
        typeof policy.attempts === "function"
          ? policy.attempts(this)
          : policy.attempts;

      for (let attempt = 1; ; attempt++) {
        try {
          return await method.apply(this, args);
        } catch (error) {
          if (error instanceof Unretryable) {
            throw error.reason;
          }
          if (attempt >= attempts || policy.when?.(error) === false) {
            throw error;
          }
          await policy.onRetry?.(this, { error, attempt });
        }
      }
    };
  };
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #75** (2026-12-23): **Bump uuid from 10.0.0 to 14.0.3 in /arc/v0 in the npm_and_yarn group across 1 directory**
  *Symptoms*: Bumps the npm_and_yarn group with 1 update in the /arc/v0 directory: [uuid](https://github.com/uuidjs/uuid).  Updates `uuid` from 10.0.0 to 14.0.3 <details> <summary>Release notes</summary> <p><em>Sourced from <a href="https://github.com/uuidjs/uuid/releases">uuid's releases</a>.</em></p> <blockquote> <h2>v14.0.3</h2> <h2><a href="https://github.com/uuidjs/uuid/compare/v14.0.2...v14.0.3">14.0.3</a> (2026-10-09)</h2> <h3>Bug Fixes</h3> <ul> <li>fix CITGM <a href="https://redirect.github.com/uuidjs/uuid/issues/1154">#1154</a> (<a href="https://redirect.github.com/uuidjs/uuid/issues/981">#981</a>) (<a href="https://github.com/uuidjs/uuid/commit/b44f159d5a4af4eb7a144ab35dcabcfd58ef0aac">b44f159</a>)</li> </ul> <h2>v14.0.2</h2> <h2><a href="https://github.com/uuidjs/uuid/compare/v14.0.1...v14.0.2">14.0.2</a> (2026-08-18)</h2> <h3>Bug Fixes</h3> <ul> <li><strong>v1:</strong> carry nsecs overflow into the timestamp's high bits (<a href="https://redirect.github.com/uuidjs/uuid/issues/972">#972</a>) (<a href="https://github.com/uuidjs/uuid/commit/6adcc1d81bfaeb653c49d9b7ca7b0579244ae60c">6adcc1d</a>)</li> <li><strong>v1:</strong> set the multicast bit on v1Bytes's own randomly-generated node (<a href="https://redirect.github.com/uuidjs/uuid/issues/973">#973</a>) (<a href="https://github.com/uuidjs/uuid/commit/b1da338815af4d919295eacb33aae340e372232a">b1da338</a>)</li> <li><strong>v7:</strong> align default seq formula in v7Bytes with updateV7State (<a href="https://redirect.github.com

- **Issue #74** (2026-12-22): **Bump uuid from 10.0.0 to 14.0.3 in /arc/ref in the npm_and_yarn group across 1 directory**
  *Symptoms*: Bumps the npm_and_yarn group with 1 update in the /arc/ref directory: [uuid](https://github.com/uuidjs/uuid).  Updates `uuid` from 10.0.0 to 14.0.3 <details> <summary>Release notes</summary> <p><em>Sourced from <a href="https://github.com/uuidjs/uuid/releases">uuid's releases</a>.</em></p> <blockquote> <h2>v14.0.3</h2> <h2><a href="https://github.com/uuidjs/uuid/compare/v14.0.2...v14.0.3">14.0.3</a> (2026-10-09)</h2> <h3>Bug Fixes</h3> <ul> <li>fix CITGM <a href="https://redirect.github.com/uuidjs/uuid/issues/1154">#1154</a> (<a href="https://redirect.github.com/uuidjs/uuid/issues/981">#981</a>) (<a href="https://github.com/uuidjs/uuid/commit/b44f159d5a4af4eb7a144ab35dcabcfd58ef0aac">b44f159</a>)</li> </ul> <h2>v14.0.2</h2> <h2><a href="https://github.com/uuidjs/uuid/compare/v14.0.1...v14.0.2">14.0.2</a> (2026-08-18)</h2> <h3>Bug Fixes</h3> <ul> <li><strong>v1:</strong> carry nsecs overflow into the timestamp's high bits (<a href="https://redirect.github.com/uuidjs/uuid/issues/972">#972</a>) (<a href="https://github.com/uuidjs/uuid/commit/6adcc1d81bfaeb653c49d9b7ca7b0579244ae60c">6adcc1d</a>)</li> <li><strong>v1:</strong> set the multicast bit on v1Bytes's own randomly-generated node (<a href="https://redirect.github.com/uuidjs/uuid/issues/973">#973</a>) (<a href="https://github.com/uuidjs/uuid/commit/b1da338815af4d919295eacb33aae340e372232a">b1da338</a>)</li> <li><strong>v7:</strong> align default seq formula in v7Bytes with updateV7State (<a href="https://redirect.github.co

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

### Incident Patch 1: `709b55b4` (2026-12-30)
**Commit Message**: Add ARC dataset for puzzle ea786f4a

The dataset annotates the puzzle's three original training pairs and its
test pair with one world model. Each input is a full square plate of one
color with a single hole in its center. In the output the hole has
opened along both diagonals. The one object is the plate. It lists its
empty cells in `holes`, and the rules extend this list to every cell of
the plate that lies as many columns as rows from the hole.

- arc/dataset/dataset.ea786f4a.json: 4 pairs with 4 instances, canvas
  EXACT, one validation rule, whose message is the only quote.
- arc/README.md: its paragraphs and the counts that go with them.
- arc/dataset.pdf: regenerated, 85 datasets.
- .github/workflows/arc.yml: the puzzle joins the reporting list.
- arc/agentic/arc.config.json: ea786f4a is the default puzzle.
- arc/docs/ARC-NUC-ea786f4a.md: the progress record.

The dataset grammar already covers the dataset and did not change: all
1,196 programs derive from it, and each of its 107 narrowings refuses
one. The dataset needs no Nucleoid enhancement. The Rejected NUC 279
already proposes the bare spellings of the datasets' quotes, so the
round started no NUC.

The scored run of a

**File**: `.github/workflows/arc.yml` (modified, +1/-0)
```diff
@@ -123,6 +123,7 @@ env:
     3af2c5a8
     f9012d9b
     a740d043
+    ea786f4a
 
 defaults:
   run:
```

**File**: `arc/README.md` (modified, +85/-24)
```diff
@@ -716,7 +716,7 @@ constructor argument may hold a single item, as the `joints` of the first piece
 of every chain in `dataset.234bbc79.json`, or none, as the `holes` of the wall
 in `dataset.f2829549.json`.
 
-This paragraph holds for thirty-five of the 84 datasets; the next ones describe
+This paragraph holds for thirty-five of the 85 datasets; the next ones describe
 `dataset.27a28665.json`, `dataset.746b3537.json`, `dataset.b1948b0a.json`,
 `dataset.4c4377d9.json`, `dataset.49d1d64f.json`, `dataset.d511f180.json`,
 `dataset.88a62173.json`, `dataset.9dfd6313.json`, `dataset.a79310a0.json`,
@@ -732,8 +732,9 @@ This paragraph holds for thirty-five of the 84 datasets; the next ones describe
 `dataset.99fa7670.json`, `dataset.bd4472b8.json`, `dataset.f25ffba3.json`,
 `dataset.a3df8b1e.json`, `dataset.e179c5f4.json`, `dataset.239be575.json`,
 `dataset.d406998b.json`, `dataset.ba26e723.json`, `dataset.a87f7484.json`,
-`dataset.2dee498d.json`, `dataset.3af2c5a8.json`, `dataset.f9012d9b.json`
-and `dataset.a740d043.json`, whose rules select the kind.
+`dataset.2dee498d.json`, `dataset.3af2c5a8.json`, `dataset.f9012d9b.json`,
+`dataset.a740d043.json` and `dataset.ea786f4a.json`, whose rules select the
+kind.
 Every class takes `kind: str = 'default'` first. The constructor starts with
 `this.kind is kind`, then assigns `x`, `y`, `width`, `height`, `orientation`,
 `volume` and any descriptive properties in parameter order. The default names
@@ -1438,12 +1439,23 @@ $Object.kind is l9100 if any ground in Object: ground.width * ground.height > $O
 `l9100` is the picture, and `l3652` the ground, as in `dataset.f76d97a5.json`:
 no other object has a larger box. The statement does not ask whether the ground
 fills the canvas, because in the solver's practice copies it does not. It gives
-the same kinds in every order of the rules and of the objects. No other dataset
+the same kinds in every order of the rules and of the objects.
+
+`dataset.ea786f4a.json`, of 30-Dec-2026, selects its one kind from an object's
+cells and `holes`, as `dataset.f9012d9b.json` does, but asks for exactly one
+hole:
+
+```nuc
+$Object.kind is l9100 if $Object.holes@first.length is 1 and $Object.volume@first + 1 is $Object.width * $Object.height else unknown
+```
+
+`l9100` is a plate that is full but for this one cell. The two counts are read
+with `@first`, because the transformation opens more holes. No other dataset
 selects its kinds by rule.
 
 A dataset has a validation rule only when its transformation depends on an
-assumption that a correctly measured object can still break. Thirty-nine of the
-84 datasets have one; `dataset.a87f7484.json` alone has two. Such a rule opens
+assumption that a correctly measured object can still break. Forty of the 85
+datasets have one; `dataset.a87f7484.json` alone has two. Such a rule opens
 their `declarations` as a class-level `if` without a kind guard and throws when
 an input object breaks the assumption; only in `dataset.746b3537.json`,
 `dataset.4c4377d9.json`, `dataset.49d1d64f.json`, `dataset.88a62173.json`,
@@ -1452,19 +1464,19 @@ an input object breaks the assumption; only in `dataset.746b3537.json`,
 `dataset.67385a82.json`, `dataset.7b7f7511.json`, `dataset.94f9d214.json`,
 `dataset.8e5a5113.json`, `dataset.234bbc79.json`, `dataset.bc1d5164.json`,
 `dataset.1b2d62fb.json`, `dataset.bdad9b1f.json`, `dataset.1e0a9b12.json`,
-`dataset.6430c8c4.json`, `dataset.f9012d9b.json`, `dataset.99b1bc43.json`,
-`dataset.239be575.json`, `dataset.a87f7484.json`, `dataset.a740d043.json` and
-`dataset.2dee498d.json` does it follow the rules that settle the kind, and all
-of these but the first, the fourth, the ninth and the four before the last test
-the kind as well.
+`dataset.6430c8c4.json`, `dataset.f9012d9b.json`, `dataset.ea786f4a.json`,
+`dataset.99b1bc43.json`, `dataset.239be575.json`, `dataset.a87f7484.json`,
+`dataset.a740d043.json` and `dataset.2dee498d.json` does it follow the rules
+that settle the kind, and all of these but the first, the fourth, the ninth and
+the four before the last test the kind as well.
 For example, a block must reach the edge that its mirror image lies against:
 
 ```nuc
 if $Object.x + $Object.width@first is not canvas_width:
     throw 'Object {{$Object.id}} must reach the right edge of the canvas'
 ```
 
-The forty rules state assumptions of three sorts. The first is a relation
+The forty-one rules state assumptions of three sorts. The first is a relation
 between objects: `dataset.4c4377d9.json` requires a block,
 `dataset.49d1d64f.json` a picture and `dataset.f9012d9b.json` a pattern to be
 the only object on its canvas, `dataset.a740d043.json` at most two objects, a
@@ -1500,10 +1512,11 @@ list that a rule reads: `dataset.25d8a9c8.json`, `dataset.5582e5ca.json` and
 `dataset.0520fde7.json`, `dataset.44f52bb0.json`, `dataset.99b1bc43.json` and
 `dataset.a87f7484.json` one entry of `points`, and `dataset.f2829549.json`,
 `dataset.94f9d214.json`, `dataset.1b2d62fb.js
```

**File**: `arc/agentic/arc.config.json` (modified, +1/-1)
```diff
@@ -1,5 +1,5 @@
 {
-  "puzzle_id": "a740d043",
+  "puzzle_id": "ea786f4a",
   "paths": {
     "puzzles": "../data/training",
     "datasets": "../dataset",
```

**File**: `arc/dataset/dataset.ea786f4a.json` (added, +187/-0)
```diff
@@ -0,0 +1,187 @@
+{
+  "class_declaration": "class Object(x: int, y: int, width: int, height: int, orientation: int, volume: int, holes: list):\n    this.x is x\n    this.y is y\n    this.width is width\n    this.height is height\n    this.orientation is orientation\n    this.volume is volume\n    this.holes is holes",
+  "declarations": [
+    "$Object.kind is l9100 if $Object.holes@first.length is 1 and $Object.volume@first + 1 is $Object.width * $Object.height else unknown",
+    "if $Object.kind is not l9100:\n    throw 'Object {{$Object.id}} must be a whole plate, full but for the one cell in its holes'",
+    "if $Object.kind is l9100:\n    $Object.holes is (those row in $Object.y..<$Object.y + $Object.height, column in $Object.x..<$Object.x + $Object.width: any hole in $Object.holes@first: Math.abs(column - hole[0]) is Math.abs(row - hole[1])).map(cell => [cell.column, cell.row])\n    $Object.volume is $Object.width * $Object.height - $Object.holes.length"
+  ],
+  "output_canvas": "EXACT",
+  "dataset": [
+    {
+      "input_matrix": [
+        [1, 1, 1],
+        [1, 0, 1],
+        [1, 1, 1]
+      ],
+      "output_matrix": [
+        [0, 1, 0],
+        [1, 0, 1],
+        [0, 1, 0]
+      ],
+      "instances": [
+        {
+          "instance_name": "oafafd7bd1159",
+          "input_instance_matrix": [
+            [1, 1, 1],
+            [1, 0, 1],
+            [1, 1, 1]
+          ],
+          "output_instance_matrix": [
+            [0, 1, 0],
+            [1, 0, 1],
+            [0, 1, 0]
+          ],
+          "implementation": "oafafd7bd1159 is Object(x=0, y=0, width=3, height=3, orientation=0, volume=8, holes=[[1, 1]])",
+          "input_value": {"height":3,"holes":[[1,1]],"id":"oafafd7bd1159","orientation":0,"volume":8,"width":3,"x":0,"y":0},
+          "output_value": {"height":3,"holes":[[0,0],[2,0],[1,1],[0,2],[2,2]],"id":"oafafd7bd1159","kind":"l9100","orientation":0,"volume":4,"width":3,"x":0,"y":0}
+        }
+      ]
+    },
+    {
+      "input_matrix": [
+        [2, 2, 2, 2, 2],
+        [2, 2, 2, 2, 2],
+        [2, 2, 0, 2, 2],
+        [2, 2, 2, 2, 2],
+        [2, 2, 2, 2, 2]
+      ],
+      "output_matrix": [
+        [0, 2, 2, 2, 0],
+        [2, 0, 2, 0, 2],
+        [2, 2, 0, 2, 2],
+        [2, 0, 2, 0, 2],
+        [0, 2, 2, 2, 0]
+      ],
+      "instances": [
+        {
+          "instance_name": "od03182fe2fff",
+          "input_instance_matrix": [
+            [2, 2, 2, 2, 2],
+            [2, 2, 2, 2, 2],
+            [2, 2, 0, 2, 2],
+            [2, 2, 2, 2, 2],
+            [2, 2, 2, 2, 2]
+          ],
+          "output_instance_matrix": [
+            [0, 2, 2, 2, 0],
+            [2, 0, 2, 0, 2],
+            [2, 2, 0, 2, 2],
+            [2, 0, 2, 0, 2],
+            [0, 2, 2, 2, 0]
+          ],
+          "implementation": "od03182fe2fff is Object(x=0, y=0, width=5, height=5, orientation=0, volume=24, holes=[[2, 2]])",
+          "input_value": {"height":5,"holes":[[2,2]],"id":"od03182fe2fff","orientation":0,"volume":24,"width":5,"x":0,"y":0},
+          "output_value": {"height":5,"holes":[[0,0],[4,0],[1,1],[3,1],[2,2],[1,3],[3,3],[0,4],[4,4]],"id":"od03182fe2fff","kind":"l9100","orientation":0,"volume":16,"width":5,"x":0,"y":0}
+        }
+      ]
+    },
+    {
+      "input_matrix": [
+        [3, 3, 3, 3, 3, 3, 3],
+        [3, 3, 3, 3, 3, 3, 3],
+        [3, 3, 3, 3, 3, 3, 3],
+        [3, 3, 3, 0, 3, 3, 3],
+        [3, 3, 3, 3, 3, 3, 3],
+        [3, 3, 3, 3, 3, 3, 3],
+        [3, 3, 3, 3, 3, 3, 3]
+      ],
+      "output_matrix": [
+        [0, 3, 3, 3, 3, 3, 0],
+        [3, 0, 3, 3, 3, 0, 3],
+        [3, 3, 0, 3, 0, 3, 3],
+        [3, 3, 3, 0, 3, 3, 3],
+        [3, 3, 0, 3, 0, 3, 3],
+        [3, 0, 3, 3, 3, 0, 3],
+        [0, 3, 3, 3, 3, 3, 0]
+      ],
+      "instances": [
+        {
+          "instance_name": "od51d90fa1d47",
+          "input_instance_matrix": [
+            [3, 3, 3, 3, 3, 3, 3],
+            [3, 3, 3, 3, 3, 3, 3],
+            [3, 3, 3, 3, 3, 3, 3],
+            [3, 3, 3, 0, 3, 3, 3],
+            [3, 3, 3, 3, 3, 3, 3],
+            [3, 3, 3, 3, 3, 3, 3],
+            [3, 3, 3, 3, 3, 3, 3]
+          ],
+          "output_instance_matrix": [
+            [0, 3, 3, 3, 3, 3, 0],
+            [3, 0, 3, 3, 3, 0, 3],
+            [3, 3, 0, 3, 0, 3, 3],
+            [3, 3, 3, 0, 3, 3, 3],
+            [3, 3, 0, 3, 0, 3, 3],
+            [3, 0, 3, 3, 3, 0, 3],
+            [0, 3, 3, 3, 3, 3, 0]
+          ],
+          "implementation": "od51d90fa1d47 is Object(x=0, y=0, width=7, height=7, orientation=0, volume=48, holes=[[3, 3]])",
+          "input_value": {"height":7,"holes":[[3,3]],"id":"od51d90fa1d47","orientation":0,"volume":48,"width":7,"x":0,"y":0},
+          "output_value": {"height":7,"holes":[[0,0],[6,0],[1,1],[5,1],[2,2],[4,2],[3,3],[2,4],[4,4],[1,5],[5,5],[0,6],[6,6]],"id":"od51d90fa1d47","kind":"l9100","orientation":0,"volume":36,"width":7,"x":0,"y":0}
+        }
+      ]
+    },
+    {
+  
```

**File**: `arc/docs/ARC-NUC-ea786f4a.md` (added, +229/-0)
```diff
@@ -0,0 +1,229 @@
+# ARC-NUC-ea786f4a -- Open the Hole along Its Diagonals
+
+Progress record for ARC training puzzle `ea786f4a`: its instruction dataset, the
+solver and Nucleoid changes it needed, its runs, and what is still open.
+
+| Item | Status |
+| --- | --- |
+| Puzzle | [`data/training/ea786f4a.json`](../data/training/ea786f4a.json) |
+| Instruction dataset | [`dataset.ea786f4a.json`](../dataset/dataset.ea786f4a.json): the puzzle's 3 original training pairs and its test pair, 4 instances, one plate per pair; the rules open the plate's hole along both diagonals; committed with this record |
+| Output canvas | `EXACT` |
+| Nucleoid enhancements | None requested, so no proposal strategy was selected and strategy learning did not apply; the rules use the plural description of [NUC 228](../../docs/nuc-0228.md), the integer ranges of [NUC 148](../../docs/nuc-0148.md), the quantifier of [NUC 62](../../docs/nuc-0062.md), the `is` assignments of [NUC 93](../../docs/nuc-0093.md), the conditional words of [NUC 94](../../docs/nuc-0094.md), the `is` and `is not` comparisons of [NUC 86](../../docs/nuc-0086.md), the `@first` anchors of [NUC 53](../../docs/nuc-0053.md) and [NUC 55](../../docs/nuc-0055.md), and the interpolated message of [NUC 187](../../docs/nuc-0187.md); no quote-free NUC was started, because the Rejected [NUC 279](../../docs/nuc-0279.md) already proposes the bare spellings of the datasets' quotes |
+| Solver changes | None applied; two are suggested, not applied: refuse an empty drawing of an object that has cells, and compare a list of places in a description with the grid |
+| Solver runs | 11 local runs of `agentic` on 30-Dec-2026 (UTC), the scored run among them, all exact matches |
+| Updated | 30-Dec-2026 |
+
+## Puzzle
+
+Each training input is a full square of one color with a single empty cell in
+its center. In the output, both diagonals through this cell are empty as well,
+from corner to corner. Every other cell stays as it is, and the grid keeps its
+size.
+
+`/arc-dataset` chose this puzzle by default, among the 320 training puzzles
+other than the genesis puzzle `3aa6fb7a` and those with a dataset. Its largest
+training matrix has the fewest cells, 49, like that of others, and among those
+its training matrices have the fewest cells in all, 166.
+
+## Gestalt overview
+
+- **Whole grid.** An input shows a plain square plate with a small hole in its
+  middle. An output shows the same plate, crossed out by an empty X.
+- **Figures.** The plate is seen first, then the hole in it. The four triangles
+  of an output are only what the X leaves of the plate.
+- **Relations.** The plate reaches all four edges of the grid. The hole is
+  equally far from all of them, and the arms of the X cross there.
+- **Change.** Nothing moves and nothing changes its color. The hole opens along
+  both diagonals, from 1 empty cell to 5, 9, and 13.
+- **World model.** The one object is the whole plate, the figure seen first. The
+  hole has no cell, so it is a property of the plate. Nothing finer is needed.
+
+## Dataset
+
+The dataset holds the three original training pairs in source order, followed at
+the same level by the puzzle's test pair, which the same rules annotate. Each
+pair has one object, the plate. Besides the six standard entries the class takes
+`holes`, the places of the empty cells in the plate's box:
+
+```nuc
+class Object(x: int, y: int, width: int, height: int, orientation: int, volume: int, holes: list):
+
+$Object.kind is l9100 if $Object.holes@first.length is 1 and $Object.volume@first + 1 is $Object.width * $Object.height else unknown
+
+if $Object.kind is not l9100:
+    throw 'Object {{$Object.id}} must be a whole plate, full but for the one cell in its holes'
+
+if $Object.kind is l9100:
+    $Object.holes is (those row in $Object.y..<$Object.y + $Object.height, column in $Object.x..<$Object.x + $Object.width: any hole in $Object.holes@first: Math.abs(column - hole[0]) is Math.abs(row - hole[1])).map(cell => [cell.column, cell.row])
+    $Object.volume is $Object.width * $Object.height - $Object.holes.length
+```
+
+The rules follow the user's order for a world model: the model states only an
+object's properties, the rules decide its kind from them, and only then does the
+kind transform the object.
+
+- **Kind.** A plate, `l9100`, is a box that is full but for one cell. Anything
+  else is `unknown`.
+- **Validation.** Every object must be such a plate. A part of a plate rarely
+  is one. A second hole is refused too, because the cuts through two holes can
+  take a whole edge off the plate, and its box would then be smaller than the
+  state says.
+- **Change.** A cell goes when it lies as many columns as rows from the hole.
+  The new list names all these places, and the volume is what they leave of the
+  box. Both states so describe the plate alike, and whoever draws the output
+  needs only its state and its color.
+- **Quotes.** The message of the validation rule i
```

#### Recent Merged Pull Requests:
- **PR #75** (closed): Bump uuid from 10.0.0 to 14.0.3 in /arc/v0 in the npm_and_yarn group across 1 directory (@dependabot[bot])
- **PR #74** (closed): Bump uuid from 10.0.0 to 14.0.3 in /arc/ref in the npm_and_yarn group across 1 directory (@dependabot[bot])
- **PR #72** (closed): Bump the npm_and_yarn group with 2 updates (@dependabot[bot])
- **PR #70** (2025-01-09): Variable Value in Python (@canmingir)
- **PR #69** (closed): add Python version's first test case (@gitansh-garg)
- **PR #68** (2024-12-19): Bump the npm_and_yarn group across 2 directories with 3 updates (@dependabot[bot])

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

## X. Add ARC dataset for puzzle ea786f4a

**RULE**:
When implementing operations in `.github/workflows/arc.yml`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in NucleoidAI/Nucleoid. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `709b55b4`: Add ARC dataset for puzzle ea786f4a. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `.github/workflows/arc.yml`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
    ea786f4a
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `709b55b4` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

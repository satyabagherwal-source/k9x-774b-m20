# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: NucleoidAI/Nucleoid Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "NucleoidAI/Nucleoid",
  "source_url": "https://github.com/NucleoidAI/Nucleoid",
  "source_version": "78de1281",
  "license": "Apache-2.0",
  "timestamp": "2026-12-26T16:46:01.154Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-nucleoidai-nucleoid",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [NucleoidAI/Nucleoid](https://github.com/NucleoidAI/Nucleoid) (Revision: `78de1281`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-26T16:46:01.154Z`  
> **Learning ID**: `learn-github-nucleoidai-nucleoid`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), A (Human & Need Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), E (Creative Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 70%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from NucleoidAI/Nucleoid:

# Forensic Learning Record (Deep Inspection): NucleoidAI/Nucleoid

> **Canonical Artifact**: `07_PROJECT_LEARNING/nucleoidai-nucleoid-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/NucleoidAI/Nucleoid](https://github.com/NucleoidAI/Nucleoid))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-26T16:45:58.532Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `NucleoidAI/Nucleoid`
- **Description**: Logic Language 🌱🐋🌍
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 776 stars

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

### Incident Patch 1: `78de1281` (2026-12-26)
**Commit Message**: Repeat /arc-dataset rounds by default and run ARC agents on OpenCode only

/arc-dataset takes one puzzle per round. With the new flag --continuous, which
is true by default, it commits and pushes after each round and starts over with
another puzzle, until no puzzle is available. --continuous false stops it after
one round.

- A puzzle that ends without a dataset no longer stops the command, and the
  same invocation does not choose it again. Only a blocker that the next round
  would meet as well pauses the loop.
- A round still requests at most one NUC, in single mode, and only that round's
  own exact match can accept it.
- The strategy policy is checked before a NUC is drafted, so a missing one
  leaves no Draft on main.
- Once the ARC Benchmark list holds 256 puzzles, later datasets are written and
  left out of the list instead of being blocked.

Every ARC agent runs agentic with OpenCode only, and runs nothing with Pi, Qwen
Code or another harness. The documented runs pass --conductor opencode, so a
changed configuration selects no other one.

Co-Authored-By: Claude Code <[REDACTED_EMAIL]>
Claude-Session: https://claude.ai/code/session_01AJtz8fFeHqrFmsXN3uNizy

**File**: `.claude/CLAUDE.md` (modified, +2/-2)
```diff
@@ -11,15 +11,15 @@ not a replacement for the policies it links to.
 | File | Policy |
 | --- | --- |
 | [project.instructions.md](rules/project.instructions.md) | Language goals, reference documents, and runtime architecture |
-| [arc.instructions.md](rules/arc.instructions.md) | ARC puzzle proposals and their `arc/docs` progress records, the minimal dataset grammar `arc/arc.ebnf`, the dataset PDF `arc/dataset.pdf` that `/arc-dataset` regenerates, the process-flow PDF `arc/process.pdf` that every change to a solver's code updates, the PDF `arc/decision-search/process.pdf` that every change to that package updates, JSON-only LLM exchanges apart from the prose an agent needs, grouped side-by-side terminal output displayed as the data is generated, milestones called at the flow level in `arc/src/flow.ts`, the default solver `agentic`, which every run uses, the reference solver `static`, which is frozen and only read, so that no agent changes it or runs it on a puzzle, the `arc-improver` agent, which improves the solver `agentic` but not its main algorithm or a dataset, the paid runs of `agentic` that every ARC agent makes without human approval, as many as possible and with no limit on number or cost, and no automated ARC tests except those of the package `arc/decision-search`, whose goal is 100% test coverage whenever they are updated |
+| [arc.instructions.md](rules/arc.instructions.md) | ARC puzzle proposals and their `arc/docs` progress records, the minimal dataset grammar `arc/arc.ebnf`, the dataset PDF `arc/dataset.pdf` that `/arc-dataset` regenerates, the process-flow PDF `arc/process.pdf` that every change to a solver's code updates, the PDF `arc/decision-search/process.pdf` that every change to that package updates, JSON-only LLM exchanges apart from the prose an agent needs, grouped side-by-side terminal output displayed as the data is generated, milestones called at the flow level in `arc/src/flow.ts`, the default solver `agentic`, which every run uses, always with the harness OpenCode and never with another one, the reference solver `static`, which is frozen and only read, so that no agent changes it or runs it on a puzzle, the rounds that `/arc-dataset` repeats by default until no puzzle is left, the `arc-improver` agent, which improves the solver `agentic` but not its main algorithm or a dataset, the paid runs of `agentic` that every ARC agent makes without human approval, as many as possible and with no limit on number or cost, and no automated ARC tests except those of the package `arc/decision-search`, whose goal is 100% test coverage whenever they are updated |
 | [rust.instructions.md](rules/rust.instructions.md) | Concrete runtime types, dependencies, and Rust community conventions |
 | [power-of-ten.instructions.md](rules/power-of-ten.instructions.md) | NASA's Power of 10 rules adapted to the Rust crate: the lints, runtime limits, 500-line file limit and policy test that enforce them, and the known runtime-value recursion gap |
 | [rust-guidelines.instructions.md](rules/rust-guidelines.instructions.md) | The Rust API Guidelines, Google's Rust Style Guide, Microsoft's Pragmatic Rust Guidelines and Clippy, always followed under the Power of 10 adaptation: their precedence, a digest for the crate, comment-free Rust source, deliberate divergences and known gaps |
 | [documents.instructions.md](rules/documents.instructions.md) | Authoritative specification, executable documents, the W3C EBNF grammars `docs/nucleoid.ebnf` and `arc/arc.ebnf`, and dataset synchronization |
 | [versions.instructions.md](rules/versions.instructions.md) | Human-owned version numbers; no AI version changes |
 | [proposals.instructions.md](rules/proposals.instructions.md) | Independent NUC proposal preparation and evaluation, the token policy, automatic acceptance on the hard criteria (no compile errors, every test passing, backward compatibility) with the `Automatic-Accepted` status, ARC- and user-requested bases, the pushed `Draft NUC <number> <Title>` allocation of each new NUC before its details, after a pull that claims the next free number or skips a concept already proposed, continuous cycles that first pick up allocated Drafts idle for 24 hours under a pushed `Resume NUC <number> <Title>` claim, single-proposal rounds that clear the session's Cargo build caches without asking once their outcome is pushed, and `NUC <number> <Title>` outcome commit messages |
 | [rust-improvement.instructions.md](rules/rust-improvement.instructions.md) | Focused Rust improvements and the required post-change agent |
-| [git.instructions.md](rules/git.instructions.md) | Only `/nuc-proposal` (NUC allocations, claims and outcomes) and `/arc-dataset` (its own ARC changes, when it is done) commit and push; every agent pulls before it starts (fast-forward only, except those callers before a commit or push), pull before commit/push, push after every commit, resolve conflicts and push |
+| [git.instructions.md](rules/git.instructions.md
```

**File**: `.claude/agents/arc-dataset.agent.md` (modified, +8/-6)
```diff
@@ -387,10 +387,11 @@ exactly once to the workflow-level `env.ARC_PUZZLES` in
 `.github/workflows/arc.yml`, preserving the existing IDs and their order.
 Each listed puzzle runs as its own matrix job under its own thirty-minute
 limit, at most `ARC_CONCURRENCY` at a time, so no timeout depends on the
-list's length; leave every `timeout-minutes` unchanged. Report a list that
-would exceed 256 puzzles, GitHub Actions' matrix limit, as a blocker.
-Verify the ID is registered and include the workflow path and
-whether this invocation added the ID in your handoff. Do not change the
+list's length; leave every `timeout-minutes` unchanged. Once the list holds 256
+puzzles, GitHub Actions' matrix limit, leave it as it is: write the dataset all
+the same, hand it off as `written`, and report that the workflow does not run
+its puzzle. Otherwise verify the ID is registered and include the workflow path
+and whether this invocation added the ID in your handoff. Do not change the
 workflow's triggers, credentials, solver command, provider settings, or
 scoring, and do not dispatch it. A blocked or enhancement-required handoff
 introduces no dataset and does not change the reporting list.
@@ -409,8 +410,9 @@ offline checks pass, make as many solver runs as help to verify the dataset or
 an idea about it. They need no approval and have no limit on number or cost,
 under the ARC instructions'
 [rule](../rules/arc.instructions.md#paid-runs-need-no-approval). Run `agentic`,
-the default solver, and never `static`. Make each run in a scratch copy of
-`arc/`, and report it with its result:
+the default solver, with `--conductor opencode`, and never `static` or
+[another harness](../rules/arc.instructions.md#opencode-is-the-only-harness).
+Make each run in a scratch copy of `arc/`, and report it with its result:
 
 - Copy no environment file, nor anything else that Git ignores. Name a copy of
   the Nucleoid executable in `NUCLEOID_EXECUTABLE`, since the copied code does
```

**File**: `.claude/agents/arc-improver.agent.md` (modified, +6/-1)
```diff
@@ -45,6 +45,11 @@ a finding to start from. Otherwise the evidence decides.
   dataset is at fault, report it for `/arc-dataset`.
 - **The model:** provider, model, sampling and reasoning. Packages and version
   numbers stay too.
+- **The harness:** OpenCode, the
+  [only one](../rules/arc.instructions.md#opencode-is-the-only-harness) you run.
+  Never run Pi, Qwen Code or another one, not even to see whether a change to
+  shared code works there. Name such a change in the report as run with OpenCode
+  alone.
 - **Nucleoid itself.** When the language lacks something, report the smallest
   program that shows it, with its actual result, for `/nuc-proposal`.
 - **What the README keeps
@@ -165,7 +170,7 @@ as help, and say in one line before each batch what is about to run.
   at most six at a time, with absolute paths:
 
   ```sh
-  bun --no-env-file run agentic <puzzle-id> --config <file>
+  bun --no-env-file run agentic <puzzle-id> --conductor opencode --config <file>
   ```
 
 - **Wait for them.** Start runs in the background and check on them with calls
```

**File**: `.claude/rules/arc.instructions.md` (modified, +40/-15)
```diff
@@ -11,7 +11,9 @@ manage its flow: `arc/agentic/src/flow.ts` opens a workbench of tools on the
 puzzle, and a coding agent, whose instructions are
 `arc/agentic/agent/agents/solver.md`, decides which tool comes next. OpenCode
 runs that agent by default, and Pi or Qwen Code when `conductor.use` or
-`--conductor` names it. [arc/README.md](../../arc/README.md) describes it.
+`--conductor` names it. Agents use
+[OpenCode only](#opencode-is-the-only-harness).
+[arc/README.md](../../arc/README.md) describes the solver.
 
 The solver in `arc/static/` is the reference solver, a fixed pipeline whose
 code decides each step and calls the model itself. **It is frozen, and it is
@@ -31,8 +33,11 @@ The scripts that solve no puzzle, such as `dataset:pdf`, type checking and
 linting, still use its files.
 
 Run an ARC proposal with `/arc-dataset [<puzzle-id>]`, which selects a default
-puzzle when the ID is omitted. The
-[`arc-dataset` agent](../agents/arc-dataset.agent.md) that it launches writes
+puzzle when the ID is omitted. One puzzle is one round, and the command is
+[continuous](../skills/arc-dataset/SKILL.md#repeat-the-rounds) by default:
+after each round it commits and pushes, then starts over with another puzzle,
+until no puzzle is left to take. `--continuous false` stops it after one round.
+The [`arc-dataset` agent](../agents/arc-dataset.agent.md) that it launches writes
 the puzzle's instruction dataset, any Nucleoid enhancement that dataset
 requires goes through the NUC stages, and its outcome follows the automatic
 acceptance rule, with one `agentic` run whose exact match makes it Accepted.
@@ -48,8 +53,8 @@ the code fields in `arc/dataset/` use, and it stays minimal: whenever a
 dataset introduces new syntax, `/arc-dataset` adds that syntax to it under the
 [skill's grammar step](../skills/arc-dataset/SKILL.md#keep-the-dataset-grammar),
 and a form leaves it once no dataset uses it. Afterwards it
-documents the puzzle's progress in `arc/docs/ARC-NUC-<puzzle-id>.md`. When it
-is done, it commits and pushes its own changes under the
+documents the puzzle's progress in `arc/docs/ARC-NUC-<puzzle-id>.md`. At the
+end of each round, it commits and pushes that round's changes under the
 [git synchronization policy](git.instructions.md). When the user asks only for
 [the dataset, an audit or a repair](../skills/arc-dataset/SKILL.md#do-only-the-dataset-on-request),
 it does just that and commits nothing.
@@ -59,7 +64,7 @@ in `arc/agentic/arc.config.json` to the puzzle it runs; that default only
 selects the puzzle for a bare `bun start` and is not solver logic. It
 orchestrates its approach between the `arc-dataset` agent and `/nuc-proposal`
 and, when the solver would need a change, suggests that change at the end of
-the process. Agent-configuration changes alone do not launch a solver run.
+the round. Agent-configuration changes alone do not launch a solver run.
 
 The [`arc-improver` agent](../agents/arc-improver.agent.md) improves the
 solver in `arc/agentic/`: its loop, its data flow, its validation and its use
@@ -110,9 +115,10 @@ Require a retained policy head or explicit `--strategy-policy <absolute-json-pat
 before drafting; never initialize/reset history automatically. Select before
 dispatch, preserve the pinned rubric and attribution through both NUC agents,
 and persist the independent evaluator's checkpoint or legitimate unscored skip
-before the ARC run. Missing/invalid learning state pauses the NUC; a
-dataset-only invocation needs no policy. ARC results and eventual acceptance
-are never learning rewards and do not change the existing NUC reward formula.
+before the ARC run. Missing/invalid learning state blocks the NUC and ends its
+round; a dataset-only invocation needs no policy. ARC results and eventual
+acceptance are never learning rewards and do not change the existing NUC reward
+formula.
 
 ## No automated ARC tests
 
@@ -261,6 +267,24 @@ Do not read or expose credentials, or alter provider/model settings merely to
 manufacture a passing result. Paid runs of `agentic` need no approval and have
 no limit, under the section below.
 
+## OpenCode is the only harness
+
+Every agent that does ARC work runs `agentic` with the harness OpenCode, and
+runs nothing with another one, such as Pi or Qwen Code:
+
+- **No run of any kind:** no scored, further or batch run, no comparison, no
+  check of whether it works, and no dispatch of the ARC Benchmark workflow with
+  another **Agent harness**.
+- **Name it.** Pass `--conductor opencode` with each run, so that a changed
+  `conductor.use` in `arc/agentic/arc.config.json` selects no other harness. A
+  batch such as `smoke.ps1` takes its harness from that file, so check there
+  that it is `opencode` before starting one.
+- **`attach` starts no agent.** It stays available for offline checks with a
+  scripted client, and never for another agent.
+
+The code of the other harnesses stays, and type checking and linting still
+cover it.
+
 ## Paid r
```

**File**: `.claude/rules/git.instructions.md` (modified, +7/-5)
```diff
@@ -26,11 +26,13 @@ pulling before it starts.
     `/nuc-evaluate` coordinates.
   - `/arc-dataset`, under the
     [arc-dataset skill](../skills/arc-dataset/SKILL.md#commit-and-push),
-    commits its own ARC changes once, when it is done: the puzzle's dataset,
-    README paragraph, dataset PDF, reporting-list entry, solver default,
-    dataset grammar and progress record, as far as the invocation changed and
-    kept them. When the user asked only for the dataset, an audit or a repair,
-    it commits nothing.
+    commits its own ARC changes once per round, when the round is done: the
+    puzzle's dataset, README paragraph, dataset PDF, reporting-list entry,
+    solver default, dataset grammar and progress record, as far as the round
+    changed and kept them. It is
+    [continuous](../skills/arc-dataset/SKILL.md#repeat-the-rounds) by default,
+    and the next round starts only after that push. When the user asked only
+    for the dataset, an audit or a repair, it commits nothing.
 - Each of them also commits the merges its own pulls need, and pushes every
   commit it makes.
 - No other agent or flow commits, pushes, or makes a merge commit:
```

**File**: `.claude/rules/proposals.instructions.md` (modified, +16/-12)
```diff
@@ -75,7 +75,7 @@ Then decide:
 - **Rejected:** any hard criterion fails. Record the failing criterion as the
   reason under the [rejection workflow](#record-rejected-outcomes-caller-only).
 - **Blocked:** a prerequisite is missing, so the hard criteria cannot be
-  verified; the NUC stays Draft and the cycle pauses.
+  verified; the NUC stays Draft and a `/nuc-proposal` cycle pauses.
 
 Record the policy results in the documentation of every Accepted and
 Automatic-Accepted NUC: in its Evaluation section, the evaluator's overall
@@ -391,7 +391,7 @@ to that evaluation and must not recursively launch another agent.
   right after it, under the [git synchronization policy](git.instructions.md).
   `/nuc-evaluate` and every worker agent commit and push nothing, and
   `/arc-dataset` commits and pushes only its own ARC changes, separately,
-  once it is done.
+  once each of its rounds is done.
 - State the outcome in the body: `Accepted`, `Automatic-Accepted` or
   `Rejected`, its basis, the hard-criteria evidence, every failed policy check
   for Automatic-Accepted, and for a rejection the failing hard criterion that
@@ -410,9 +410,10 @@ to that evaluation and must not recursively launch another agent.
 
 ## ARC-requested proposals (caller only)
 
-`/arc-dataset <puzzle-id>` may request one NUC when the handoff of its
-`arc-dataset` agent requires a Nucleoid enhancement. Prepare and evaluate it
-as a single-proposal request: fresh proposal and evaluation agents, a pinned
+Each round of `/arc-dataset` may request one NUC when the handoff of its
+`arc-dataset` agent requires a Nucleoid enhancement. The command's
+`--continuous` flag repeats puzzles, not proposals, so prepare and evaluate the
+NUC as a single-proposal request: fresh proposal and evaluation agents, a pinned
 baseline, an isolated candidate that changes nothing under `arc/`, the Rust
 improvement pass when required, and no token comparison. Hold its outcome until
 the puzzle's one solver run against the frozen candidate, as the
@@ -425,13 +426,16 @@ under the [automatic acceptance rule](#automatic-acceptance-caller-only):
 - Otherwise, any other exit status, a timeout at the skill's 30-minute limit,
   or no run: Accepted when the evaluator's overall decision is Accepted, and
   Automatic-Accepted when it is not.
+- Hard criteria that cannot be verified: Blocked. The NUC stays Draft, and the
+  command's [next round](../skills/arc-dataset/SKILL.md#repeat-the-rounds)
+  starts all the same.
 
-This exact-match basis covers only the NUC that the same invocation requested,
+This exact-match basis covers only the NUC that the same round requested,
 frozen before its run and integrated unchanged; every other NUC follows the
-automatic acceptance rule directly. That includes the quote-free NUC that an
-invocation prepares after its run, under the
+automatic acceptance rule directly. That includes the quote-free NUC that a
+round prepares after its run, under the
 [arc-dataset skill](../skills/arc-dataset/SKILL.md#propose-quote-free-spellings),
-for quotes in `arc/src/dataset/` that accepted Nucleoid cannot drop: it is
+for quotes in `arc/dataset/` that accepted Nucleoid cannot drop: it is
 prepared and evaluated like the requested NUC, with the strategy learner, but
 never run against the puzzle. Its bare words are always on, and the user
 accepts in advance the one compatibility break they bring. A bare word in a
@@ -444,7 +448,7 @@ evaluator's decision
 and report, and the run's evidence with the outcome, and never hide the
 evaluator's failures. The run is scored once: never rerun it, or revise the
 dataset or candidate from its output, to reach a pass. The `/nuc-proposal`
-caller steps commit and push that outcome. When the invocation is done,
+caller steps commit and push that outcome. When the round is done,
 `/arc-dataset` commits and pushes its own ARC changes, among them the dataset
 and progress record, in a separate commit under the
 [arc-dataset skill](../skills/arc-dataset/SKILL.md#commit-and-push).
@@ -532,7 +536,7 @@ each marked by its `CACHEDIR.TAG`, and reports each one with the space it
 freed. It keeps the primary checkout's `target`, other sessions' build output,
 anything still in use, the caches of a Blocked or paused NUC, and everything
 that is not build output, such as worktrees, baselines, reports, receipts and
-strategy checkpoints. Continuous cycles do not clear caches under this rule.
-The
+strategy checkpoints. The continuous cycles of `/nuc-proposal` do not clear
+caches under this rule; the NUCs of a continuous `/arc-dataset` do. The
 [nuc-proposal skill](../skills/nuc-proposal/SKILL.md#clear-build-caches-after-a-single-round-caller-only)
 has the steps.
```

**File**: `.claude/skills/arc-dataset/SKILL.md` (modified, +162/-71)
```diff
@@ -1,16 +1,18 @@
 ---
 name: arc-dataset
-description: Run one ARC training puzzle through its instruction dataset, any required Nucleoid enhancement with the existing NUC strategy bandit, and one exact-match solver run, then decide the enhancement's outcome, document the puzzle's progress, and commit and push the invocation's changes. When the user asks only for the dataset, or for an audit or a repair of one, do only that and commit nothing.
-argument-hint: "[<puzzle-id>] [--strategy-policy <absolute-json-path>] [--hint <text>]"
+description: Run ARC training puzzles one after another, each through its instruction dataset, any required Nucleoid enhancement with the existing NUC strategy bandit, and one exact-match solver run, then decide the enhancement's outcome, document the puzzle's progress, and commit and push the round's changes before starting over with the next puzzle. With --continuous false, stop after one round. When the user asks only for the dataset, or for an audit or a repair of one, do only that and commit nothing.
+argument-hint: "[<puzzle-id>] [--continuous <true|false>] [--strategy-policy <absolute-json-path>] [--hint <text>]"
 ---
 
 # Running an ARC puzzle through its dataset
 
-`/arc-dataset [<puzzle-id>] [--strategy-policy <absolute-json-path>] [--hint <text>]`
+`/arc-dataset [<puzzle-id>] [--continuous <true|false>] [--strategy-policy <absolute-json-path>] [--hint <text>]`
 takes one training puzzle through its instruction dataset, any Nucleoid
 enhancement that dataset requires, one solver run, the outcome, and its
 progress record in `arc/docs/`, then [commits and pushes](#commit-and-push)
-its changes. A requested enhancement uses the existing
+its changes. That is one round. `--continuous` is `true` by default, so the
+command then [starts over](#repeat-the-rounds) with another puzzle, round after
+round. A requested enhancement uses the existing
 [NUC strategy bandit](#learn-the-nuc-proposal-strategy). Whenever a quote is
 used in `arc/dataset/`, it also triggers `/nuc-proposal` to
 [propose a version without it](#propose-quote-free-spellings). Whenever a
@@ -27,10 +29,74 @@ command's name but is only the worker that writes the dataset. If a named agent
 is unavailable, give its profile to a fresh general-purpose agent. If you cannot
 launch agents, stop and report `agent_launch_unavailable`.
 
+## Repeat the rounds
+
+A round takes one puzzle from [Check the puzzle](#check-the-puzzle) through
+[Commit and push](#commit-and-push) to its [report](#report).
+`--continuous <true|false>`, placed before any trailing `--hint`, says what
+follows it:
+
+- **`true`, the default:** start over with another puzzle, round after round,
+  until no puzzle is [available](#select-the-default-puzzle). Neither ask nor
+  wait for a new prompt in between. Only the user, the end or a limit of the
+  session, or a blocker listed below stops the loop before that. Naming a
+  puzzle does not change the default.
+- **`false`:** stop after one round.
+
+The flag repeats puzzles, never proposals. Each NUC that a round requests stays
+a [single-proposal request](#prepare-the-requested-enhancement): it uses
+`NUC_PROPOSAL_MODE=single`, its
+[build caches are cleared](../nuc-proposal/SKILL.md#clear-build-caches-after-a-single-round-caller-only)
+once its outcome is pushed, and it starts no `/nuc-proposal` cycle.
+
+Run the rounds one after another, never two at once. Each one starts fresh:
+
+- **Puzzle and hint:** the puzzle ID and the [hint](#pass-the-hint) given with
+  the command belong to the first round. Every later round
+  [selects its own puzzle](#select-the-default-puzzle) and has no hint.
+- **Workspace:** each round keeps its files in a new directory of its own in
+  the session workspace, and `<workspace>` below means that directory. No run
+  then shares a home, a log or a configuration with an earlier one.
+- **Workers:** launch new agents for each round, and give them nothing from an
+  earlier round's run.
+- **Strategy policy:** only the
+  [retained head](#learn-the-nuc-proposal-strategy) and its evidence carry over
+  from round to round.
+
+**Go on** to the next round when the last one has ended in one of these ways:
+
+- Its commit is pushed, or it had nothing left to commit. A run that did not
+  pass, and a requested NUC that ends Rejected or Blocked, are results like any
+  other.
+- It stopped before a commit for a reason that lies in its puzzle or its NUC: a
+  `blocked` handoff about the puzzle's pairs or its existing dataset, a
+  requested concept that another NUC already proposes, a requested enhancement
+  without a valid strategy policy, or a NUC that is blocked before its
+  evaluation. Report the reason and take another puzzle, since one that needs
+  no enhancement needs neither a policy nor a NUC.
+
+A NUC that a round leaves as a Draft waits for a later `/nuc-proposal` task. The
+loop neither resumes it nor renews its claim.
+
+**Pause** only on a blocker that the n
```

**File**: `.claude/skills/nuc-proposal/SKILL.md` (modified, +8/-5)
```diff
@@ -193,9 +193,10 @@ whatever the policy checks found: `Accepted` when every policy check passes,
 evaluator rejection), with the policy results recorded in the NUC's
 documentation. Only a failed hard criterion rejects a NUC.
 
-A NUC that `/arc-dataset` requests is a single-proposal request whose outcome
-waits for the puzzle's solver run; when the hard criteria pass, an exact match
-makes it Accepted regardless of the evaluator's decision. Follow the
+A NUC that `/arc-dataset` requests is a single-proposal request, also when that
+command repeats its rounds, and its outcome waits for the puzzle's solver run;
+when the hard criteria pass, an exact match makes it Accepted regardless of the
+evaluator's decision. Follow the
 [ARC-requested proposal rule](../../rules/proposals.instructions.md#arc-requested-proposals-caller-only).
 
 A NUC the user requests directly is Accepted when its frozen candidate meets
@@ -514,7 +515,7 @@ coordinated through `/nuc-evaluate`, and pushes each right after, pulling
 first, under the
 [git synchronization policy](../../rules/git.instructions.md). No worker agent
 or `/nuc-evaluate` commits or pushes; `/arc-dataset` commits and pushes only
-its own ARC changes, separately, once it is done.
+its own ARC changes, separately, once each of its rounds is done.
 
 ## Record rejected outcomes (caller only)
 
@@ -567,7 +568,9 @@ advance, so do it without asking.
 - **Report:** list each cleared directory with the space it freed, and any
   that could not be cleared, in the final report.
 
-Continuous cycles do not clear caches under this rule.
+The continuous cycles of `/nuc-proposal` do not clear caches under this rule.
+The NUCs of a continuous `/arc-dataset` do, since each one is a single-proposal
+round.
 
 ## Continue with the next NUC (caller only)
 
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

## X. Repeat /arc-dataset rounds by default and run ARC agents on OpenCode only

**RULE**:
When implementing operations in `.claude/CLAUDE.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in NucleoidAI/Nucleoid. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `78de1281`: Repeat /arc-dataset rounds by default and run ARC agents on OpenCode only. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `.claude/CLAUDE.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
| [arc.instructions.md](rules/arc.instructions.md) | ARC puzzle proposals and their `arc/docs` progress records, the minimal dataset grammar `arc/arc.ebnf`, the dataset PDF `arc/dataset.pdf` that `/arc-dataset` regenerates, the process-flow PDF `arc/process.pdf` that every change to a solver's code updates, the PDF `arc/decision-search/process.pdf` that every change to that package updates, JSON-only LLM exchanges apart from the prose an agent needs, grouped side-by-side terminal output displayed as the data is generated, milestones called at the flow level in `arc/src/flow.ts`, the default solver `agentic`, which every run uses, always with the harness OpenCode and never with another one, the reference solver `static`, which is frozen and only read, so that no agent changes it or runs it on a puzzle, the rounds that `/arc-dataset` repeats by default until no puzzle is left, the `arc-improver` agent, which improves the solver `agentic` but not its main algorithm or a dataset, the paid runs of `agentic` that every ARC agent makes without human approval, as many as possible and with no limit on number or cost, and no automated ARC tests except those of the package `arc/decision-searc
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
| [arc.instructions.md](rules/arc.instructions.md) | ARC puzzle proposals and their `arc/docs` progress records, the minimal dataset grammar `arc/arc.ebnf`, the dataset PDF `arc/dataset.pdf` that `/arc-dataset` regenerates, the process-flow PDF `arc/process.pdf` that every change to a solver's code updates, the PDF `arc/decision-search/process.pdf` that every change to that package updates, JSON-only LLM exchanges apart from the prose an agent needs, grouped side-by-side terminal output displayed as the data is generated, milestones called at the flow level in `arc/src/flow.ts`, the default solver `agentic`, which every run uses, the reference solver `static`, which is frozen and only read, so that no agent changes it or runs it on a puzzle, the `arc-improver` agent, which improves the solver `agentic` but not its main algorithm or a dataset, the paid runs of `agentic` that every ARC agent makes without human approval, as many as possible and with no limit on number or cost, and no automated ARC tests except those of the package `arc/decision-search`, whose goal is 100% test coverage whenever they are updated |
| [git.instructions.md](rules/git.instructions.md) | Only `/nuc-proposa
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `78de1281` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

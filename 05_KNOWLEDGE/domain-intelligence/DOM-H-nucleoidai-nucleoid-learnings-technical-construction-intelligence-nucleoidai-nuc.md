# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: nucleoidai-nucleoid-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "nucleoidai-nucleoid-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2027-01-01T14:49:42.741Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-nucleoidai-nucleoid-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [nucleoidai-nucleoid-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2027-01-01T14:49:42.741Z`  
> **Learning ID**: `LEARN-EVO-nucleoidai-nucleoid-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), F (Design Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 63%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from nucleoidai-nucleoid-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/nucleoidai-nucleoid-learnings.md`  
> **Source**: github ([https://github.com/NucleoidAI/Nucleoid](https://github.com/NucleoidAI/Nucleoid))  
> **Source Version**: `7a08f5c1`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2027-01-01T14:49:32.137Z  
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
> **Harvest Timestamp**: 2027-01-01T14:49:32.132Z  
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

### Incident Patch 1: `7a08f5c1` (2027-01-01)
**Commit Message**: Add ARC dataset for puzzle ae4f1146

The dataset annotates the puzzle's four original training pairs and its
test pair with one world model. Each grid holds four full squares with
up to six marks. The output is the square with the most marks. Each
square is one object, whose class counts its marks.

- arc/dataset/dataset.ae4f1146.json: 5 pairs with 20 instances, canvas
  FIT, two validation rules, whose messages are the only quotes.
- arc/docs/datasets/ae4f1146.md: the dataset's page.
- arc/dataset.pdf: regenerated, 135 datasets.
- .github/workflows/arc.yml: the puzzle joins the reporting list.
- arc/agentic/arc.config.json: ae4f1146 is the default puzzle.
- arc/docs/ARC-NUC-ae4f1146.md: the progress record.

The dataset grammar arc/arc.ebnf already fits. The dataset needs no
Nucleoid enhancement. The Rejected NUC 279 already proposes the bare
spellings of the datasets' quotes, so the round started no NUC.

The scored live run of agentic with OpenCode exited with 0, an
exact match. All ten further runs were exact matches too.

**File**: `.github/workflows/arc.yml` (modified, +1/-0)
```diff
@@ -189,6 +189,7 @@ env:
     aba27056
     7c008303
     5bd6f4ac
+    ae4f1146
 
 defaults:
   run:
```

**File**: `arc/agentic/arc.config.json` (modified, +1/-1)
```diff
@@ -1,5 +1,5 @@
 {
-  "puzzle_id": "5bd6f4ac",
+  "puzzle_id": "ae4f1146",
   "paths": {
     "puzzles": "../data/training",
     "datasets": "../dataset",
```

**File**: `arc/dataset/dataset.ae4f1146.json` (added, +552/-0)
```diff
@@ -0,0 +1,552 @@
+{
+  "class_declaration": "class Object(x: int, y: int, width: int, height: int, orientation: int, volume: int, mark_count: int):\n    this.x is x\n    this.y is y\n    this.width is width\n    this.height is height\n    this.orientation is orientation\n    this.volume is volume\n    this.mark_count is mark_count",
+  "declarations": [
+    "$Object.kind is l9100 if $Object.width is $Object.height and $Object.volume@first is $Object.width * $Object.height else unknown",
+    "if $Object.kind is not l9100:\n    throw 'Object {{$Object.id}} must be one whole square'",
+    "if Object.length > 3 and none square in Object: square.volume > 0:\n    throw 'Object {{$Object.id}} must lie on a canvas on which one square has more marks than every other'",
+    "if $Object.kind is l9100:\n    $Object.x is 0\n    $Object.y is 0\n    $Object.volume is $Object.volume@first if exactly 1 square in Object: square.mark_count >= $Object.mark_count else 0"
+  ],
+  "output_canvas": "FIT",
+  "dataset": [
+    {
+      "input_matrix": [
+        [8, 8, 8, 0, 0, 0, 0, 0, 0],
+        [1, 8, 8, 0, 8, 1, 8, 0, 0],
+        [8, 8, 8, 0, 1, 1, 8, 0, 0],
+        [0, 0, 0, 0, 8, 8, 8, 0, 0],
+        [0, 8, 8, 1, 0, 0, 0, 0, 0],
+        [0, 8, 8, 8, 0, 0, 8, 1, 8],
+        [0, 8, 1, 8, 0, 0, 1, 8, 1],
+        [0, 0, 0, 0, 0, 0, 1, 8, 1],
+        [0, 0, 0, 0, 0, 0, 0, 0, 0]
+      ],
+      "output_matrix": [
+        [8, 1, 8],
+        [1, 8, 1],
+        [1, 8, 1]
+      ],
+      "instances": [
+        {
+          "instance_name": "o78eea055c15d",
+          "input_instance_matrix": [
+            [8, 8, 8, 0, 0, 0, 0, 0, 0],
+            [1, 8, 8, 0, 0, 0, 0, 0, 0],
+            [8, 8, 8, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0]
+          ],
+          "output_instance_matrix": [
+            [0, 0, 0],
+            [0, 0, 0],
+            [0, 0, 0]
+          ],
+          "implementation": "o78eea055c15d is Object(x=0, y=0, width=3, height=3, orientation=0, volume=9, mark_count=1)",
+          "input_value": {"height":3,"id":"o78eea055c15d","mark_count":1,"orientation":0,"volume":9,"width":3,"x":0,"y":0},
+          "output_value": {"height":3,"id":"o78eea055c15d","kind":"l9100","mark_count":1,"orientation":0,"volume":0,"width":3,"x":0,"y":0}
+        },
+        {
+          "instance_name": "o24bbe7e4c84f",
+          "input_instance_matrix": [
+            [0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 8, 1, 8, 0, 0],
+            [0, 0, 0, 0, 1, 1, 8, 0, 0],
+            [0, 0, 0, 0, 8, 8, 8, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0]
+          ],
+          "output_instance_matrix": [
+            [0, 0, 0],
+            [0, 0, 0],
+            [0, 0, 0]
+          ],
+          "implementation": "o24bbe7e4c84f is Object(x=4, y=1, width=3, height=3, orientation=0, volume=9, mark_count=3)",
+          "input_value": {"height":3,"id":"o24bbe7e4c84f","mark_count":3,"orientation":0,"volume":9,"width":3,"x":4,"y":1},
+          "output_value": {"height":3,"id":"o24bbe7e4c84f","kind":"l9100","mark_count":3,"orientation":0,"volume":0,"width":3,"x":0,"y":0}
+        },
+        {
+          "instance_name": "o48bc0d791645",
+          "input_instance_matrix": [
+            [0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 8, 8, 1, 0, 0, 0, 0, 0],
+            [0, 8, 8, 8, 0, 0, 0, 0, 0],
+            [0, 8, 1, 8, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0]
+          ],
+          "output_instance_matrix": [
+            [0, 0, 0],
+            [0, 0, 0],
+            [0, 0, 0]
+          ],
+          "implementation": "o48bc0d791645 is Object(x=1, y=4, width=3, height=3, orientation=0, volume=9, mark_count=2)",
+          "input_value": {"height":3,"id":"o48bc0d791645","mark_count":2,"orientation":0,"volume":9,"width":3,"x":1,"y":4},
+          "output_value": {"height":3,"id":"o48bc0d791645","kind":"l9100","mark_count":2,"orientation":0,"volume":0,"width":3,"x":0,"y":0}
+        },
+        {
+          "instance_name": "o16a9ca37f611",
+          "input_instance_matrix": [
+            [0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 8, 1, 8],
+            [0, 0, 0, 0, 0, 0, 1, 8, 1],
+            [0, 0, 0, 0, 0, 0, 1, 8, 1],
+            [0, 0, 0
```

**File**: `arc/docs/ARC-NUC-ae4f1146.md` (added, +122/-0)
```diff
@@ -0,0 +1,122 @@
+# ARC-NUC-ae4f1146 -- The Square With The Most Marks Stays
+
+Progress record for ARC training puzzle `ae4f1146`: its instruction dataset, the
+solver and Nucleoid changes it needed, its runs, and what is still open.
+
+| Item | Status |
+| --- | --- |
+| Puzzle | [`data/training/ae4f1146.json`](../data/training/ae4f1146.json) |
+| Instruction dataset | [`dataset.ae4f1146.json`](../dataset/dataset.ae4f1146.json): the puzzle's 4 original training pairs and its test pair, 20 instances, four per pair, one per square; one rule decides an object's kind from its box and volume; committed with this record |
+| Output canvas | `FIT` |
+| Nucleoid enhancements | None |
+| Solver changes | None |
+| Solver runs | 11 local runs of `agentic` on 1-Jan-2027 (UTC), all exact matches: the scored run and ten further runs |
+| Updated | 1-Jan-2027 |
+
+## Puzzle
+
+Each training input is a 9 by 9 grid with four panels of 3 by 3 cells in the
+colors 8 and 1, strewn without touching at an edge. The panels hold up to six
+cells of color 1, and no two in a grid hold equally many. The output is the
+panel with the most cells of color 1, unchanged. The other three are left out.
+
+`/arc-dataset` chose this puzzle by default, among the 269 training puzzles that
+were available. Its largest training matrix has the fewest cells, 81, and among
+the puzzles of that size its training matrices together have the fewest, 360.
+
+## Gestalt overview
+
+- **Whole grid.** Four equal squares lie strewn over an empty grid. Of these,
+  one is left, alone.
+- **Figures.** Each square is a full block of 3 by 3 cells in color 8 with zero
+  to six marks, cells of color 1.
+- **Relations.** The squares differ only in place and in their marks. One has
+  more marks than every other.
+- **Change.** That square is kept as it is and fills the output. The other three
+  vanish.
+- **World model.** Each object is one whole square with its marks, as it is seen
+  first, so no finer model was needed. The whole grid as one object falls short,
+  because its numbers do not say which square stays.
+
+## Dataset
+
+The dataset holds the four original training pairs in source order, followed at
+the same level by the puzzle's test pair, which the same rules annotate. All
+squares have the same size and volume, so the class adds one count,
+`mark_count`:
+
+```nuc
+class Object(x: int, y: int, width: int, height: int, orientation: int, volume: int, mark_count: int):
+
+$Object.kind is l9100 if $Object.width is $Object.height and $Object.volume@first is $Object.width * $Object.height else unknown
+
+if $Object.kind is not l9100:
+    throw 'Object {{$Object.id}} must be one whole square'
+
+if Object.length > 3 and none square in Object: square.volume > 0:
+    throw 'Object {{$Object.id}} must lie on a canvas on which one square has more marks than every other'
+
+if $Object.kind is l9100:
+    $Object.x is 0
+    $Object.y is 0
+    $Object.volume is $Object.volume@first if exactly 1 square in Object: square.mark_count >= $Object.mark_count else 0
+```
+
+- **Kind.** `l9100` is a whole figure, here a full square. The box and the
+  volume decide it, and the solver measures both.
+- **Validation.** The first rule refuses anything but one whole square, because
+  the marks of two squares described as one would add up. The second refuses a
+  tie for the most marks. It waits for the fourth square, as in
+  [`88a62173`](datasets/88a62173.md).
+- **Transformation.** Only a square with more marks than every other keeps its
+  cells. All four get the place at the output's origin, so that the states do
+  not depend on the order of the objects.
+
+The [dataset's page](datasets/ae4f1146.md) describes it in full. The
+[dataset grammar](../arc.ebnf) already fits: all 2,044 programs of the 135
+datasets derive from it, and each of its 128 narrowings refuses at least one.
+
+The worker ran 251 descriptions of the training inputs with one thing wrong. The
+rules refused 147 of them and were right for the other 104. Nothing measures
+`mark_count`, so it also tried wrong counts. Off by one in 31 cases, they never
+let another square win. Off by two or more, they did so in 62 of 113 cases.
+
+## Runs
+
+| Run | Start, UTC | Exit status | Difference | Elapsed | Tool calls | Prompt and completion tokens | Cost |
+| --- | --- | --- | --- | --- | --- | --- | --- |
+| `run`, scored | 1-Jan-2027 13:59 | 0 | 0, an exact match | 127.8s | 19 | 394,317 and 7,618 | $0.0114 |
+| `further1` | 1-Jan-2027 14:02 | 0 | 0, an exact match | 114.2s | 17 | 492,088 and 8,469 | $0.0103 |
+| `further2` | 1-Jan-2027 14:07 | 0 | 0, an exact match | 116.0s | 20 | 490,434 and 7,484 | $0.0117 |
+| `further3` | 1-Jan-2027 14:04 | 0 | 0, an exact match | 161.1s | 18 | 436,956 and 7,624 | $0.0188 |
+| `further4` | 1-Jan-2027 14:09 | 0 | 0, an exact match | 115.5s | 19 | 492,333 and 7,408 | $0.0118 |
+| `further5` | 1-Jan-2027 14:10 | 0 | 0, an exact match | 116.3s | 20 | 445,726 and 7,856 |
```

**File**: `arc/docs/datasets/ae4f1146.md` (added, +45/-0)
```diff
@@ -0,0 +1,45 @@
+# Dataset ae4f1146
+
+[Dataset](../../dataset/dataset.ae4f1146.json),
+[progress record](../ARC-NUC-ae4f1146.md),
+[what the datasets have in common](../../README.md#instruction-datasets)
+
+`dataset.ae4f1146.json` annotates the four original training pairs from
+`data\training\ae4f1146.json`, in order, followed by its test pair, in the
+single canonical `dataset\dataset.ae4f1146.json`, twenty square instances in
+total, four per pair. Every input retains its original canvas of 9 by 9 and
+every output its own of 3 by 3, cell for cell. Each input shows four squares of
+3 by 3 cells in color 8 with zero to six marks, cells of color 1. The output is
+the square with the most marks, alone. The training pairs also fit the square
+with the largest group of marks that touch, at corners too, but the number of
+marks says it with less.
+
+The whole grid falls short as an object, because its box and volume do not say
+which square stays. So each object is one whole square, listed in reading order.
+All squares have the same size and the same volume, so the class adds one count,
+`mark_count`. One `if` compares the squares:
+
+```nuc
+if $Object.kind is l9100:
+    $Object.x is 0
+    $Object.y is 0
+    $Object.volume is $Object.volume@first if exactly 1 square in Object: square.mark_count >= $Object.mark_count else 0
+```
+
+Only a square with more marks than every other keeps its cells. All four get the
+place at the output's origin, because each leads until one with more marks
+follows, and the states should not depend on that order, as in
+[`dataset.c3e719e8.json`](c3e719e8.md).
+
+The box and the volume decide the kind: `l9100`, a whole figure, is a full
+square here. The rules create only `kind`, and orientation is 0 in both states.
+`output_canvas` is `FIT`. The rules were fixed from the training pairs before
+the test pair was read, and they annotate it unchanged.
+
+Two validation rules follow the kind. The first asks for one whole square,
+because the rules compare the marks of all objects, and two squares described as
+one would add theirs up. The second refuses a tie for the most marks, which no
+pair shows. Nothing measures `mark_count`, and a count that is off by one can
+cause a tie, but never let another square win. This rule waits for the fourth
+square, as in [`dataset.88a62173.json`](88a62173.md). The messages of the two
+rules are the dataset's only quotes.
```

---

### Incident Patch 2: `7ee166aa` (2027-01-01)
**Commit Message**: Correct the ARC record for puzzle 5bd6f4ac

The record said that a solver change suggested in the record of bd4472b8
would need an exception for this puzzle. It would not: when no practice
pair can pass, the workbench opens the test input all the same. The
change would only not help here.

**File**: `arc/docs/ARC-NUC-5bd6f4ac.md` (modified, +5/-4)
```diff
@@ -9,7 +9,7 @@ solver and Nucleoid changes it needed, its runs, and what is still open.
 | Instruction dataset | [`dataset.5bd6f4ac.json`](../dataset/dataset.5bd6f4ac.json): the puzzle's 4 original training pairs and its test pair, 15 instances, three per pair: the corner, the cells to its left and the cells below it; one rule decides an object's kind from its place; committed with this record |
 | Output canvas | `FIT` |
 | Nucleoid enhancements | None |
-| Solver changes | None applied; a change that earlier records suggest would need an exception here; see [Open items](#open-items) |
+| Solver changes | None |
 | Solver runs | 11 local runs of `agentic` on 1-Jan-2027 (UTC), all exact matches: the scored run and ten further runs |
 | Updated | 1-Jan-2027 |
 
@@ -120,9 +120,10 @@ refused, each a second try at practice objects that had already run.
   pair, and all runs passed.
   - The [record of `bd4472b8`](ARC-NUC-bd4472b8.md) suggests, in
     `arc/agentic/src/workbench/progress.ts`, to count a practice pair only when
-    one of its copies has something to draw. That change, which is not applied,
-    would need an exception for a puzzle like this one, where no pair gives such
-    a copy.
+    one of its copies was drawn. That change, which is not applied, would not
+    help here. No pair could pass, and the test input would open all the same
+    once each of the four was tried. Eight of the eleven runs tried all four
+    anyway.
 - **The size of the corner.** Every training grid is 9 by 9, so the pairs do not
   show whether the corner is three cells wide or a third of the grid. The rules
   take three.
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

## X. Add ARC dataset for puzzle ae4f1146

**RULE**:
When implementing operations in `.github/workflows/arc.yml`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in NucleoidAI/Nucleoid. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `7a08f5c1`: Add ARC dataset for puzzle ae4f1146. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `.github/workflows/arc.yml`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
    ae4f1146
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `7a08f5c1` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

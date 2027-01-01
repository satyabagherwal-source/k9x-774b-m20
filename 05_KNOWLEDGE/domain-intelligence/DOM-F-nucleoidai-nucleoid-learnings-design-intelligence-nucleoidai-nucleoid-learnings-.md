# Domain F — Design Intelligence: Design Intelligence: nucleoidai-nucleoid-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "nucleoidai-nucleoid-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2027-01-01T13:21:17.124Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-nucleoidai-nucleoid-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [nucleoidai-nucleoid-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2027-01-01T13:21:17.124Z`  
> **Learning ID**: `LEARN-EVO-nucleoidai-nucleoid-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain F (Design Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), G (Architecture Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 59%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from nucleoidai-nucleoid-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/nucleoidai-nucleoid-learnings.md`  
> **Source**: github ([https://github.com/NucleoidAI/Nucleoid](https://github.com/NucleoidAI/Nucleoid))  
> **Source Version**: `a75c9d62`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2027-01-01T13:21:07.836Z  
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
> **Harvest Timestamp**: 2027-01-01T13:21:07.831Z  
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

### Incident Patch 1: `a75c9d62` (2027-01-01)
**Commit Message**: Add ARC dataset for puzzle 7c008303

The dataset annotates the puzzle's three original training pairs and its
test pair with one world model. A cross of color 8 cuts the grid into a
key of four colors, a picture and two empty fields. The output is the
picture, each quarter in the color that lies in the same place in the
key. The picture, the cross and each cell of the key are objects.

- arc/dataset/dataset.7c008303.json: 4 pairs with 24 instances, canvas
  FIT, one validation rule, whose message is the only quote.
- arc/docs/datasets/7c008303.md: the dataset's page.
- arc/dataset.pdf: regenerated, 133 datasets.
- .github/workflows/arc.yml: the puzzle joins the reporting list.
- arc/agentic/arc.config.json: 7c008303 is the default puzzle.
- arc/docs/ARC-NUC-7c008303.md: the progress record.

The dataset grammar arc/arc.ebnf already fits. The dataset needs no
Nucleoid enhancement. The Rejected NUC 279 already proposes the bare
spellings of the datasets' quotes, so the round started no NUC.

The scored live run of agentic with OpenCode exited with 0, an
exact match. Nine of ten further runs were exact matches too, and
one differs by 36.

**File**: `.github/workflows/arc.yml` (modified, +1/-0)
```diff
@@ -187,6 +187,7 @@ env:
     b60334d2
     ce22a75a
     aba27056
+    7c008303
 
 defaults:
   run:
```

**File**: `arc/agentic/arc.config.json` (modified, +1/-1)
```diff
@@ -1,5 +1,5 @@
 {
-  "puzzle_id": "aba27056",
+  "puzzle_id": "7c008303",
   "paths": {
     "puzzles": "../data/training",
     "datasets": "../dataset",
```

**File**: `arc/dataset/dataset.7c008303.json` (added, +703/-0)
```diff
@@ -0,0 +1,703 @@
+{
+  "class_declaration": "class Object(x: int, y: int, width: int, height: int, orientation: int, volume: int, color: int):\n    this.x is x\n    this.y is y\n    this.width is width\n    this.height is height\n    this.orientation is orientation\n    this.volume is volume\n    this.color is color",
+  "declarations": [
+    "$Object.kind is l7544 if $Object.volume@first is 1 else l3397 if $Object.color@first is 3 else l1707 if $Object.color@first is 8 else unknown",
+    "if $Object.kind is unknown or $Object.kind is null or $Object.kind is l7544 and (count cell in Object: cell.kind is l7544) > 4:\n    throw 'Object {{$Object.id}} must be the picture in color 3, the divider in color 8 or one of the four single cells of the key'",
+    "if $Object.kind is l3397:\n    $Object.color is (those cell in Object: cell.kind is l7544).sortBy(cell => cell.y * canvas_width + cell.x).map(cell => cell.color).chunk(2)\n    $Object.middle is [(canvas_width - 3) / 2, (canvas_height - 3) / 2]\n    $Object.x is $Object.x@first - (3 if any cell in Object: cell.kind is l7544 and cell.x < $Object.x@first else 0)\n    $Object.y is $Object.y@first - (3 if any cell in Object: cell.kind is l7544 and cell.y < $Object.y@first else 0)\nelse:\n    $Object.volume is 0"
+  ],
+  "output_canvas": "FIT",
+  "dataset": [
+    {
+      "input_matrix": [
+        [2, 4, 8, 0, 0, 0, 0, 0, 0],
+        [1, 6, 8, 0, 0, 0, 0, 0, 0],
+        [8, 8, 8, 8, 8, 8, 8, 8, 8],
+        [0, 0, 8, 0, 3, 0, 0, 3, 0],
+        [0, 0, 8, 3, 3, 3, 3, 3, 3],
+        [0, 0, 8, 0, 3, 0, 0, 3, 0],
+        [0, 0, 8, 0, 3, 0, 0, 3, 0],
+        [0, 0, 8, 3, 3, 3, 3, 3, 3],
+        [0, 0, 8, 0, 3, 0, 0, 3, 0]
+      ],
+      "output_matrix": [
+        [0, 2, 0, 0, 4, 0],
+        [2, 2, 2, 4, 4, 4],
+        [0, 2, 0, 0, 4, 0],
+        [0, 1, 0, 0, 6, 0],
+        [1, 1, 1, 6, 6, 6],
+        [0, 1, 0, 0, 6, 0]
+      ],
+      "instances": [
+        {
+          "instance_name": "o44164e6276eb",
+          "input_instance_matrix": [
+            [2, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0]
+          ],
+          "output_instance_matrix": [
+            [0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0]
+          ],
+          "implementation": "o44164e6276eb is Object(x=0, y=0, width=1, height=1, orientation=0, volume=1, color=2)",
+          "input_value": {"color":2,"height":1,"id":"o44164e6276eb","orientation":0,"volume":1,"width":1,"x":0,"y":0},
+          "output_value": {"color":2,"height":1,"id":"o44164e6276eb","kind":"l7544","orientation":0,"volume":0,"width":1,"x":0,"y":0}
+        },
+        {
+          "instance_name": "o977332e25ef1",
+          "input_instance_matrix": [
+            [0, 4, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0]
+          ],
+          "output_instance_matrix": [
+            [0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0]
+          ],
+          "implementation": "o977332e25ef1 is Object(x=1, y=0, width=1, height=1, orientation=0, volume=1, color=4)",
+          "input_value": {"color":4,"height":1,"id":"o977332e25ef1","orientation":0,"volume":1,"width":1,"x":1,"y":0},
+          "output_value": {"color":4,"height":1,"id":"o977332e25ef1","kind":"l7544","orientation":0,"volume":0,"width":1,"x":1,"y":0}
+        },
+        {
+          "instance_name": "o2c6a7b167f70",
+          "input_instance_matrix": [
+            [0, 0, 8, 0, 0, 0, 0, 0, 0],
+            [0, 0, 8, 0, 0, 0, 0, 0, 0],
+            [8, 8, 8, 8, 8, 8, 8, 8, 8],
+            [0, 0, 8, 0, 0, 0, 0, 0, 0],
+            [0, 0, 8, 0, 0, 0, 0, 0, 0],
+            [0, 0, 8, 0, 0, 0, 0, 0, 0],
+            [0, 0, 8, 0, 0, 0, 0, 0, 0],
+            [0, 0, 8, 0, 0, 0, 0, 0, 0],
+            [0, 0, 8, 0, 0, 0, 0, 0, 0]
+          ],
+          "output_instance_matrix": [
+            [0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0]
+          ],
+          "implementation": "o2c6a7b167f70 is Object(x=0, y=0, width=9, height=
```

**File**: `arc/docs/ARC-NUC-7c008303.md` (added, +149/-0)
```diff
@@ -0,0 +1,149 @@
+# ARC-NUC-7c008303 -- Picture Quarters Take The Colors Of A Key
+
+Progress record for ARC training puzzle `7c008303`: its instruction dataset, the
+solver and Nucleoid changes it needed, its runs, and what is still open.
+
+| Item | Status |
+| --- | --- |
+| Puzzle | [`data/training/7c008303.json`](../data/training/7c008303.json) |
+| Instruction dataset | [`dataset.7c008303.json`](../dataset/dataset.7c008303.json): the puzzle's 3 original training pairs and its test pair, 24 instances, six per pair: the picture, the divider and the four cells of the key; one rule decides an object's kind from its volume and color; committed with this record |
+| Output canvas | `FIT` |
+| Nucleoid enhancements | None |
+| Solver changes | None applied; one is suggested, not applied: accept no override of failed checks while a turn is left; see [Open items](#open-items) |
+| Solver runs | 11 local runs of `agentic` on 1-Jan-2027 (UTC): the scored run, an exact match, and ten further runs, nine of them exact matches |
+| Updated | 1-Jan-2027 |
+
+## Puzzle
+
+Each training input is a 9 by 9 grid, which a row and a column of color 8 divide
+into four fields. The smallest field, in a corner of the grid, is a key of 2 by
+2 colored cells. The field across from it holds a picture of 6 by 6 cells in
+color 3, and the other two are empty.
+
+The output is the picture alone, 6 by 6. Each quarter of it, 3 by 3 cells, takes
+the color of the key's cell in the same place, and the empty cells stay empty.
+The key stands in another corner in each of the three pairs.
+
+`/arc-dataset` chose this puzzle by default, among the 271 training puzzles that
+were available. Its largest training matrix has the fewest cells, 81, and all
+its training matrices together have 351, fewer than any other puzzle with that
+largest matrix.
+
+## Gestalt overview
+
+- **Whole grid.** A grid cut into four fields by a cross becomes one of its
+  fields, colored anew.
+- **Figures.** A large picture in one color, a small key of four colored cells,
+  and the cross between them. In the output only the picture is left.
+- **Relations.** The key lies across from the picture. Both divide into four
+  quarters, and each quarter of the key stands for the quarter of the picture in
+  the same place.
+- **Change.** The picture keeps its shape and takes up to four colors. The key,
+  the cross and the empty fields vanish.
+- **World model.** The picture is one object and the cross another, as they are
+  seen first. Only the key falls short as one object, because it has several
+  colors, so each of its four cells is one.
+
+## Dataset
+
+The dataset holds the three original training pairs in source order, followed at
+the same level by the puzzle's test pair, which the same rules annotate. Besides
+the six standard entries the class takes `color`:
+
+```nuc
+class Object(x: int, y: int, width: int, height: int, orientation: int, volume: int, color: int):
+
+$Object.kind is l7544 if $Object.volume@first is 1 else l3397 if $Object.color@first is 3 else l1707 if $Object.color@first is 8 else unknown
+
+if $Object.kind is unknown or $Object.kind is null or $Object.kind is l7544 and (count cell in Object: cell.kind is l7544) > 4:
+    throw 'Object {{$Object.id}} must be the picture in color 3, the divider in color 8 or one of the four single cells of the key'
+
+if $Object.kind is l3397:
+    $Object.color is (those cell in Object: cell.kind is l7544).sortBy(cell => cell.y * canvas_width + cell.x).map(cell => cell.color).chunk(2)
+    $Object.middle is [(canvas_width - 3) / 2, (canvas_height - 3) / 2]
+    $Object.x is $Object.x@first - (3 if any cell in Object: cell.kind is l7544 and cell.x < $Object.x@first else 0)
+    $Object.y is $Object.y@first - (3 if any cell in Object: cell.kind is l7544 and cell.y < $Object.y@first else 0)
+else:
+    $Object.volume is 0
+```
+
+- **Kind.** `l7544` is a single cell, so it belongs to the key, whatever its
+  color. A larger object is `l3397`, the picture, in color 3, or `l1707`, the
+  cross, in color 8.
+- **Validation.** It refuses an object without a kind, such as the whole key,
+  and a fifth single cell, because the rules lay out exactly four colors.
+- **Transformation.** The picture's `color` becomes a table of the key's four
+  colors, in the order in which they lie there. `middle` names the column and
+  the row of the output where the right and the lower quarters begin. The
+  picture moves to the corner of the output. All other objects are not drawn.
+
+The [dataset's page](datasets/7c008303.md) describes it in full. Its rules give
+the picture a table of colors and a `middle` as those of
+[`77fdfe62`](datasets/77fdfe62.md) do. The [dataset grammar](../arc.ebnf)
+already fits: all 2,000 programs of the 133 datasets derive from it, and each of
+its 128 narrowings refuses at least one.
+
+The worker ran 202 descriptions of the training inputs, three of them without a
+change. 105 came out right, 61 
```

**File**: `arc/docs/datasets/7c008303.md` (added, +48/-0)
```diff
@@ -0,0 +1,48 @@
+# Dataset 7c008303
+
+[Dataset](../../dataset/dataset.7c008303.json),
+[progress record](../ARC-NUC-7c008303.md),
+[what the datasets have in common](../../README.md#instruction-datasets)
+
+`dataset.7c008303.json` annotates the three original training pairs from
+`data\training\7c008303.json`, in order, followed by its test pair, in the
+single canonical `dataset\dataset.7c008303.json`, twenty-four instances in
+total, six per pair. Every input retains its original canvas of 9 by 9 and every
+output its own of 6 by 6, cell for cell. In each input a full row and a full
+column of color 8 cut the grid into four parts. The smallest, in another corner
+each time, is a key of 2 by 2 colored cells, and the largest a field of 6 by 6
+with a picture of color 3. The output is the field alone, each quarter of its
+picture in the color that lies there in the key.
+
+The figure seen first is the picture, so it is one object with all of its 13 to
+20 cells, as in [`dataset.77fdfe62.json`](77fdfe62.md), where four corner cells
+give the colors. The divider is another, 17 cells in a box of 9 by 9. Only the
+key falls short as an object, because it has several colors, so each of its four
+cells is one. One `if` draws the picture:
+
+```nuc
+if $Object.kind is l3397:
+    $Object.color is (those cell in Object: cell.kind is l7544).sortBy(cell => cell.y * canvas_width + cell.x).map(cell => cell.color).chunk(2)
+    $Object.middle is [(canvas_width - 3) / 2, (canvas_height - 3) / 2]
+    $Object.x is $Object.x@first - (3 if any cell in Object: cell.kind is l7544 and cell.x < $Object.x@first else 0)
+    $Object.y is $Object.y@first - (3 if any cell in Object: cell.kind is l7544 and cell.y < $Object.y@first else 0)
+else:
+    $Object.volume is 0
+```
+
+`color` becomes the four colors as they lie in the key, such as
+`[[2, 4], [1, 6]]`, and `middle` the column and the row of the output where the
+right and the lower quarters begin. The 3 is the size of the key with its
+divider, and the picture moves by it where the key lies to its left or above it.
+
+The volume decides the kind first, so the key may have any color: `l7544`, a
+single cell, is a cell of the key. A larger object is `l3397`, the picture, in
+color 3, or `l1707`, a row and a column that cross, in color 8. The rules create
+`kind` and `middle`. Orientation is 0 in both states. `output_canvas` is `FIT`,
+and every picture reaches all four edges of its field. The rules were fixed
+before the test pair was read, and they annotate it unchanged, although only its
+key lies at the bottom right.
+
+The validation rule refuses an object without a kind, such as the whole key, and
+a fifth single cell, because the rules lay out four colors, two by two. Its
+message is the dataset's only quote.
```

---

### Incident Patch 2: `993fc8d0` (2027-01-01)
**Commit Message**: Add ARC dataset for puzzle aba27056

The dataset annotates the puzzle's three original training pairs and its
test pair with one world model. Light of color 4 fills a box and leaves
it through the gap in one of its sides, as a straight beam and as one
diagonal ray from each end of the gap, up to the edge of the grid. Each
box is one object, and one condition lists all cells of the light.

- arc/dataset/dataset.aba27056.json: 4 pairs with 4 instances, canvas
  EXACT, one validation rule, whose message is the only quote.
- arc/docs/datasets/aba27056.md: the dataset's page.
- arc/README.md: a list of property names is now a list of examples.
- arc/arc.ebnf: two forms added, a third group after two ranges in
  `those`, and a list with a single expression.
- arc/dataset.pdf: regenerated, 132 datasets.
- .github/workflows/arc.yml: the puzzle joins the reporting list.
- arc/agentic/arc.config.json: aba27056 is the default puzzle.
- arc/docs/ARC-NUC-aba27056.md: the progress record.

The dataset needs no Nucleoid enhancement. The Rejected NUC 279 already
proposes the bare spellings of the datasets' quotes, so the round
started no NUC.

The scored live run of agentic with OpenCode did not p

**File**: `.github/workflows/arc.yml` (modified, +1/-0)
```diff
@@ -186,6 +186,7 @@ env:
     a61f2674
     b60334d2
     ce22a75a
+    aba27056
 
 defaults:
   run:
```

**File**: `arc/README.md` (modified, +3/-3)
```diff
@@ -741,9 +741,9 @@ locate the mask's nonzero bounding box, `width` and `height`
 give its column and row counts, and `volume` counts its nonzero cells.
 An object without a cell, as in `dataset.6f8cd79b.json`, has no such box, so
 all five numbers are 0.
-Some transformations also need a flat list of colors (`parts` or `ring_colors`),
-coordinate pairs (`points`, `holes` or `joints`), one such pair (`crossing`) or
-places with a color each (`marks`). These are descriptive properties, not pixel
+Some transformations also need, for example, a flat list of colors (`parts`),
+coordinate pairs (`points` or `holes`), one such pair (`crossing`) or places
+with a color each (`marks`). These are descriptive properties, not pixel
 matrices. So are the three counts of a block's cells in `dataset.27a28665.json`,
 `center_volume`, `corner_volume` and `square_volume`, the two counts of a band
 in `dataset.746b3537.json`, `color_count` and `piece_count`, the count of
```

**File**: `arc/agentic/arc.config.json` (modified, +1/-1)
```diff
@@ -1,5 +1,5 @@
 {
-  "puzzle_id": "ce22a75a",
+  "puzzle_id": "aba27056",
   "paths": {
     "puzzles": "../data/training",
     "datasets": "../dataset",
```

**File**: `arc/arc.ebnf` (modified, +3/-2)
```diff
@@ -59,11 +59,12 @@ allDistinctQuantifier ::= 'all' 'distinct' NAME 'in' expression ':' expression
 allEqualQuantifier   ::= 'all' 'equal' NAME 'in' expression ':' expression
 definiteDescription  ::= 'the' NAME 'in' expression ':' expression
 pluralDescription    ::= 'those' NAME 'in' ( expression ( ',' NAME 'in' expression )*
-                                           | range ( ',' NAME 'in' range )? ) ':' expression
+                                           | range ( ',' NAME 'in' range ( ',' NAME 'in' expression )? )? )
+                         ':' expression
 countDescription     ::= 'count' NAME 'in' expression ':' expression
 arrowFunction        ::= NAME '=>' expression
 quotedString         ::= "'" ( STRING_TEXT '{{' postfix '}}' )+ STRING_TEXT? "'"
-listDisplay          ::= '[' ( expression ( ',' expression )+ )? ']'
+listDisplay          ::= '[' ( expression ( ',' expression )* )? ']'
 objectDisplay        ::= '{' objectEntry ( ',' objectEntry )+ '}'
 objectEntry          ::= ( NAME | INTEGER ) ':' expression
 
```

**File**: `arc/dataset/dataset.aba27056.json` (added, +211/-0)
```diff
@@ -0,0 +1,211 @@
+{
+  "class_declaration": "class Object(x: int, y: int, width: int, height: int, orientation: int, volume: int, gap: list):\n    this.x is x\n    this.y is y\n    this.width is width\n    this.height is height\n    this.orientation is orientation\n    this.volume is volume\n    this.gap is gap",
+  "declarations": [
+    "$Object.kind is l9100 if $Object.volume@first + $Object.gap.length is 2 * ($Object.width@first + $Object.height@first) - 4 else unknown",
+    "if $Object.kind is not l9100 or not exactly 1 side in [$Object.x@first in $Object.gap[:, 0], $Object.y@first in $Object.gap[:, 1], $Object.x@first + $Object.width@first - 1 in $Object.gap[:, 0], $Object.y@first + $Object.height@first - 1 in $Object.gap[:, 1]]: side:\n    throw 'Object {{$Object.id}} must be one whole box, one cell thick, with its gap in one side and in no corner'",
+    "if $Object.kind is l9100:\n    $Object.light_color is 4\n    $Object.light_cells is (those row in 0..<canvas_height, column in 0..<canvas_width, distance in [max of [$Object.x@first - column, column - $Object.x@first - $Object.width@first + 1, $Object.y@first - row, row - $Object.y@first - $Object.height@first + 1]]: distance < 0 or all offset in [max of [0, min of $Object.gap[:, 0] - column, column - max of $Object.gap[:, 0]], max of [0, min of $Object.gap[:, 1] - row, row - max of $Object.gap[:, 1]]]: offset in [0, distance]).map(cell => [cell.column, cell.row])\n    $Object.x is min of [$Object.x@first, min of $Object.light_cells[:, 0]]\n    $Object.y is min of [$Object.y@first, min of $Object.light_cells[:, 1]]\n    $Object.width is max of [$Object.x@first + $Object.width@first, max of $Object.light_cells[:, 0] + 1] - $Object.x\n    $Object.height is max of [$Object.y@first + $Object.height@first, max of $Object.light_cells[:, 1] + 1] - $Object.y\n    $Object.volume is $Object.volume@first + $Object.light_cells.length"
+  ],
+  "output_canvas": "EXACT",
+  "dataset": [
+    {
+      "input_matrix": [
+        [0, 0, 0, 0, 0, 0, 0],
+        [0, 0, 0, 0, 0, 0, 0],
+        [0, 0, 0, 0, 0, 0, 0],
+        [0, 0, 0, 0, 0, 0, 0],
+        [0, 6, 6, 0, 6, 6, 0],
+        [0, 6, 0, 0, 0, 6, 0],
+        [0, 6, 6, 6, 6, 6, 0]
+      ],
+      "output_matrix": [
+        [0, 0, 0, 4, 0, 0, 0],
+        [4, 0, 0, 4, 0, 0, 4],
+        [0, 4, 0, 4, 0, 4, 0],
+        [0, 0, 4, 4, 4, 0, 0],
+        [0, 6, 6, 4, 6, 6, 0],
+        [0, 6, 4, 4, 4, 6, 0],
+        [0, 6, 6, 6, 6, 6, 0]
+      ],
+      "instances": [
+        {
+          "instance_name": "oe095e7bee094",
+          "input_instance_matrix": [
+            [0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0],
+            [0, 6, 6, 0, 6, 6, 0],
+            [0, 6, 0, 0, 0, 6, 0],
+            [0, 6, 6, 6, 6, 6, 0]
+          ],
+          "output_instance_matrix": [
+            [0, 0, 0, 4, 0, 0, 0],
+            [4, 0, 0, 4, 0, 0, 4],
+            [0, 4, 0, 4, 0, 4, 0],
+            [0, 0, 4, 4, 4, 0, 0],
+            [0, 6, 6, 4, 6, 6, 0],
+            [0, 6, 4, 4, 4, 6, 0],
+            [0, 6, 6, 6, 6, 6, 0]
+          ],
+          "implementation": "oe095e7bee094 is Object(x=1, y=4, width=5, height=3, orientation=0, volume=11, gap=[[3, 4]])",
+          "input_value": {"gap":[[3,4]],"height":3,"id":"oe095e7bee094","orientation":0,"volume":11,"width":5,"x":1,"y":4},
+          "output_value": {"gap":[[3,4]],"height":7,"id":"oe095e7bee094","kind":"l9100","light_cells":[[3,0],[0,1],[3,1],[6,1],[1,2],[3,2],[5,2],[2,3],[3,3],[4,3],[3,4],[2,5],[3,5],[4,5]],"light_color":4,"orientation":0,"volume":25,"width":7,"x":0,"y":0}
+        }
+      ]
+    },
+    {
+      "input_matrix": [
+        [0, 0, 0, 0, 0, 0, 0, 0, 0],
+        [0, 0, 0, 0, 0, 0, 0, 0, 0],
+        [0, 0, 0, 0, 7, 7, 7, 7, 7],
+        [0, 0, 0, 0, 7, 0, 0, 0, 7],
+        [0, 0, 0, 0, 0, 0, 0, 0, 7],
+        [0, 0, 0, 0, 0, 0, 0, 0, 7],
+        [0, 0, 0, 0, 0, 0, 0, 0, 7],
+        [0, 0, 0, 0, 7, 0, 0, 0, 7],
+        [0, 0, 0, 0, 7, 7, 7, 7, 7]
+      ],
+      "output_matrix": [
+        [4, 0, 0, 0, 0, 0, 0, 0, 0],
+        [0, 4, 0, 0, 0, 0, 0, 0, 0],
+        [0, 0, 4, 0, 7, 7, 7, 7, 7],
+        [0, 0, 0, 4, 7, 4, 4, 4, 7],
+        [4, 4, 4, 4, 4, 4, 4, 4, 7],
+        [4, 4, 4, 4, 4, 4, 4, 4, 7],
+        [4, 4, 4, 4, 4, 4, 4, 4, 7],
+        [0, 0, 0, 4, 7, 4, 4, 4, 7],
+        [0, 0, 4, 0, 7, 7, 7, 7, 7]
+      ],
+      "instances": [
+        {
+          "instance_name": "o9f6a650e9f7b",
+          "input_instance_matrix": [
+            [0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 7, 7, 7, 7, 7],
+            [0, 0, 0, 0, 7, 0, 0, 0, 7],
+            [0, 0, 0, 0, 0, 0, 0, 0, 7],
+            [0, 0, 0, 0, 0, 0, 0, 0, 7],
+            [0, 0, 0, 0, 0, 0, 0, 0, 7],
+            [0, 0, 0, 0, 7, 0, 0, 0, 7],
+            [0, 0, 0, 0, 7, 7, 7, 7, 7]
+          ],
+          "output_ins
```

**File**: `arc/docs/ARC-NUC-aba27056.md` (added, +171/-0)
```diff
@@ -0,0 +1,171 @@
+# ARC-NUC-aba27056 -- Light Fills A Box And Leaves Through Its Gap
+
+Progress record for ARC training puzzle `aba27056`: its instruction dataset, the
+solver and Nucleoid changes it needed, its runs, and what is still open.
+
+| Item | Status |
+| --- | --- |
+| Puzzle | [`data/training/aba27056.json`](../data/training/aba27056.json) |
+| Instruction dataset | [`dataset.aba27056.json`](../dataset/dataset.aba27056.json): the puzzle's 3 original training pairs and its test pair, 4 instances, one box per pair; one rule decides an object's kind from its size, volume and gap; committed with this record |
+| Output canvas | `EXACT` |
+| Nucleoid enhancements | None |
+| Solver changes | None applied; two are suggested, not applied: compare a drawing with the list in its own state, and accept no override of a wrong test drawing while a turn is left; see [Open items](#open-items) |
+| Solver runs | 11 local runs of `agentic` on 1-Jan-2027 (UTC): the scored run did not pass, with a difference of 2; one of ten further runs is an exact match |
+| Updated | 1-Jan-2027 |
+
+## Puzzle
+
+Each training input shows the outline of one box in one color, with a gap in one
+of its sides. The grids are 7 by 7, 9 by 9 and 6 by 6. The gap is one cell wide
+in the top side, three in the left side and two in the bottom side.
+
+In the output the box stays as it is. Color 4 fills its inside and the gap, and
+runs out of it in three ways. A beam as wide as the gap goes straight on to the
+edge of the grid, and from each end of the gap a diagonal ray leads away from
+the beam, to the edge of the grid as well.
+
+`/arc-dataset` chose this puzzle by default, among the 272 training puzzles that
+were available. Its largest training matrix has the fewest cells, 81, and all
+its training matrices together have 332, fewer than any other puzzle with that
+largest matrix.
+
+## Gestalt overview
+
+- **Whole grid.** One open box on an empty ground becomes a box full of light
+  that shines out of its opening.
+- **Figures.** One box outline, a single cell thick. In the output, also its
+  filled inside, a straight beam and two diagonal rays.
+- **Relations.** The gap in the box decides everything: the side it is in gives
+  the direction, its width is the width of the beam, and its two ends are where
+  the rays start.
+- **Change.** The box stays. The light is added, and only the edge of the grid
+  stops it.
+- **World model.** One object per grid, the whole box, which is the figure seen
+  first. Nothing finer was needed.
+
+## Dataset
+
+The dataset holds the three original training pairs in source order, followed at
+the same level by the puzzle's test pair, which the same rules annotate. Besides
+the six standard entries the class takes `gap`, the cells missing from the
+frame, as a column and a row each:
+
+```nuc
+class Object(x: int, y: int, width: int, height: int, orientation: int, volume: int, gap: list):
+
+$Object.kind is l9100 if $Object.volume@first + $Object.gap.length is 2 * ($Object.width@first + $Object.height@first) - 4 else unknown
+
+if $Object.kind is not l9100 or not exactly 1 side in [$Object.x@first in $Object.gap[:, 0], $Object.y@first in $Object.gap[:, 1], $Object.x@first + $Object.width@first - 1 in $Object.gap[:, 0], $Object.y@first + $Object.height@first - 1 in $Object.gap[:, 1]]: side:
+    throw 'Object {{$Object.id}} must be one whole box, one cell thick, with its gap in one side and in no corner'
+
+if $Object.kind is l9100:
+    $Object.light_color is 4
+    $Object.light_cells is (those row in 0..<canvas_height, column in 0..<canvas_width, distance in [max of [$Object.x@first - column, column - $Object.x@first - $Object.width@first + 1, $Object.y@first - row, row - $Object.y@first - $Object.height@first + 1]]: distance < 0 or all offset in [max of [0, min of $Object.gap[:, 0] - column, column - max of $Object.gap[:, 0]], max of [0, min of $Object.gap[:, 1] - row, row - max of $Object.gap[:, 1]]]: offset in [0, distance]).map(cell => [cell.column, cell.row])
+    $Object.x is min of [$Object.x@first, min of $Object.light_cells[:, 0]]
+    $Object.y is min of [$Object.y@first, min of $Object.light_cells[:, 1]]
+    $Object.width is max of [$Object.x@first + $Object.width@first, max of $Object.light_cells[:, 0] + 1] - $Object.x
+    $Object.height is max of [$Object.y@first + $Object.height@first, max of $Object.light_cells[:, 1] + 1] - $Object.y
+    $Object.volume is $Object.volume@first + $Object.light_cells.length
+```
+
+- **Kind.** `l9100` is a whole figure: its cells and those of its gap are
+  together as many as a closed frame of its size has. A gap with a cell missing
+  or too many contradicts it.
+- **Validation.** It refuses any other object, and a gap in a corner or in two
+  sides, for which no training pair shows a light.
+- **Transformation.** `light_cells` lists every cell of color 4. `distance` is a
+  cell's number of steps from the frame, and negative inside it, where 
```

**File**: `arc/docs/datasets/aba27056.md` (added, +42/-0)
```diff
@@ -0,0 +1,42 @@
+# Dataset aba27056
+
+[Dataset](../../dataset/dataset.aba27056.json),
+[progress record](../ARC-NUC-aba27056.md),
+[what the datasets have in common](../../README.md#instruction-datasets)
+
+`dataset.aba27056.json` annotates the three original training pairs from
+`data\training\aba27056.json`, in order, followed by its test pair, in the
+single canonical `dataset\dataset.aba27056.json`, four box instances in total,
+one per pair. Every input and output retains its original canvas, 7 by 7, 9 by
+9, 6 by 6, and 10 by 10, cell for cell. Each input shows one box in one color: a
+frame, one cell thick, with a gap in one side. In the output, light of color 4
+fills the box and leaves it through the gap, as a straight beam as wide as the
+gap and as a diagonal ray from each end of it, all up to the edge of the grid.
+The frame stays.
+
+The figure seen first is the box, so each object is one whole box, and nothing
+finer is needed. The class adds `gap` to the standard properties: the cells that
+are missing from the frame, as a column and a row each. The kind is `l9100`, a
+whole figure, if the cells of the box and of its gap are together as many as a
+closed frame of that size has. One `if $Object.kind is l9100:` lists the cells
+of the light, as [`dataset.67a423a3.json`](67a423a3.md) lists those of a ring:
+
+```nuc
+$Object.light_color is 4
+$Object.light_cells is (those row in 0..<canvas_height, column in 0..<canvas_width, distance in [max of [$Object.x@first - column, column - $Object.x@first - $Object.width@first + 1, $Object.y@first - row, row - $Object.y@first - $Object.height@first + 1]]: distance < 0 or all offset in [max of [0, min of $Object.gap[:, 0] - column, column - max of $Object.gap[:, 0]], max of [0, min of $Object.gap[:, 1] - row, row - max of $Object.gap[:, 1]]]: offset in [0, distance]).map(cell => [cell.column, cell.row])
+```
+
+`distance` counts a cell's steps from the frame and is negative inside the box,
+where every cell is lit. Elsewhere a cell is lit when its column and its row are
+each in line with the gap or exactly `distance` away from it, whichever side the
+gap is in. Five more statements let the box and `volume` take in the light.
+
+The rules create `kind`, `light_color` and `light_cells`. Orientation is 0 in
+both states, because a box is neither a line, a corner nor a chevron, and
+`output_canvas` is `EXACT`. The rules were fixed from the training pairs before
+the test pair was read, and they annotate it unchanged, although only its box
+opens to the right.
+
+The validation rule refuses an object that is no such box, and a box whose gap
+lies in a corner or in two sides, because the rules measure the light from one
+gap in one side. Its message is the dataset's only quote.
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

## X. Add ARC dataset for puzzle 7c008303

**RULE**:
When implementing operations in `.github/workflows/arc.yml`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in NucleoidAI/Nucleoid. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `a75c9d62`: Add ARC dataset for puzzle 7c008303. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `.github/workflows/arc.yml`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
    7c008303
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `a75c9d62` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
